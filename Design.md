# Overview

We aim to implement an abstraction that allows the user to express operations using conventional R verbs, while computations are executed in a distributed fashion. Managing distributed computations is not trivial, however, and the optimal resource allocation depends on the problem at hand. Therefore, we also extend the R API with primitives that are specific to the distributed context.

# Abstraction

There are two layers to our abstraction. The [[darray]], [[dlist]] and [[dframe]] objects are part of the high-level, user-facing tier. Methods on those objects carry out backend-independent tasks, such as sanity checks, argument munging, etc. To carry out the work, those methods delegate to a corresponding derivative of the `Backend` class. Those derivatives are specific to the backend implementation and are abstractly constructed by the `Driver` subclass for that implementation. The user selects a backend by enabling a specific driver.

# Distributed primitives

Since we are distributing our computations, we need some way for the user to access and manipulate the mode in which the data are partitioned over the nodes of the cluster. Parameters controlling the partitioning can be passed to the data structure constructors. We also introduce the `parts()` generic for returning a (lazy) list representation of the grouping of the elements by node.

# Internal Design

First discussed on September 2, 2016 meeting with Michael Lawrence.

## Current

With the current state of ddR the work happens through `do_dmapply`, which has this function signature:
```
setMethod("do_dmapply",
          signature(driver="parallel.ddR", func="function"),
          function(driver, func, ..., MoreArgs = list(),
                   output.type = c("dlist", "dframe", "darray", "sparse_darray"),
                   nparts = NULL,
                   combine = c("default","c", "rbind", "cbind"))
```
This complicated `do_dmapply` function then handles every possible combination of inputs and outputs inside of it. I also notice that for the `parallel` backend as I've rewritten it only a small portion of this function code is specific to the parallel driver:
```
    allargs <- c(list(cl = driver@cluster,
                      fun = func,
                      MoreArgs = MoreArgs,
                      RECYCLE = FALSE, SIMPLIFY = FALSE),
                 dots)
    answer <- do.call(parallel::clusterMap, allargs)
```
All this code does then is express the computation in a call to `Map`.

The current object oriented hierarchy of the package can be seen as this:
```
DObject
    ParallelObj
```
which means that a user can't call `class` to find out if their objects are dframes, dlists, darrays. It also leads to lots of code like this:
```
setMethod("mean", "DObject", function(x,trim=0,na.rm=FALSE,...) {
if(!is.darray(x) && !is.dframe(x)) stop("mean is only supported for DArrays and DFrames")
```

## Alternative

ddR could be redesigned and built on the idea of lazy lower level chunks. This is similar to what Michael Kane and Bryan Lewis said in their [DSC presentation](http://slides.com/michaelkane/deck-15#/14). Below is a rough sketch of the responsibilities of the new packages. Note that the function signatures can't be exactly this, it's only to convey the general idea. We also don't need to rename it!

- __ddR2__ Layer used by most users
  - Requires a backend system to provide chunks.
  - Assembles chunks into distributed lists, matrices, and dataframes through `(key, chunk)` pairs.
  - Defines default standard R methods (`head`, `mean`, etc.) for all distributed objects
  - Defines convenient user facing parallel apply code like `dmapply`
  - Translates high level functions into lower level `Map(func, chunks, MoreArgs)`
  - `collect` triggers evaluation into local R object as before
- __spark.ddR2__ Storage and execution layer providing direct access to the chunks from the backend system, which is Spark in this example.
  - `chunks[[key]]` returns the individual chunk corresponding to the key, same as `ddR::parts`
  - Evaluates `Map(func, chunks, MoreArgs)` in parallel (or serial!)
  - Creates new chunked objects.

The new object oriented inheritance hierarchy would be this:
```
DObject
    DList
         Spark.DList  (OPTIONAL)
    DArray
         Spark.DArray (OPTIONAL)
    DFrame
         Spark.DFrame (OPTIONAL)
```
The driver / backend specific classes are optional because once we have `Map` and `(key, chunk)` pairs we can build all the other objects by stitching together chunks. The purpose of the driver specific classes is to extend and accelerate using dispatch on fast paths. I believe this was the original intent in ddR, although I haven't observed any places in the code where this is used. Here's what it would look like as an exported function in the `spark.ddR2`package:
```
setMethod("mean", signature(x = "Spark.DArray"), function(x) {
  jmean <- sparkapi::invoke(x@backend_object, "FastNativeJavaArrayMean")
  ... (etc.)
})
```

## Benefits

- Addresses much of the recent feedback on ddR
- Complexity of `do_dmapply` to live in only one place, as opposed to repeating it for every driver. 
- Clear, simple, minimal responsibilities for driver
- Extendable through method dispatch
- Easier to maintain, ie. for continued R Consortium Work
- Allows users access at different points for different levels of control, ie. they can go straight to the `Map(func, chunks)` if they need that.

## Costs

- Significant internal rewrite
- May break some algorithms

## Requirements for Distributed Data

Seems like there are two broad paradigms for handling large data sets. They do overlap, and interesting combinations can happen between them.

__Embarrassingly Parallel__ maps the same function over a set of data, ie `lapply` in base R.
- R's `parallel`, `snow` etc. can potentially scale to large data if they have a function generating it, ie. reading from disk
- Hadoop MapReduce
- Spark RDD

__Key Value__ store large data sets. More sophisticated than above since they're not restricted to the `map` paradigm.
- Redis database
- Apache Cassandra
- NetWorkSpaces (NWS) (and Linda, tuple spaces, etc.)
- File Servers. The familiar file directory system.
- Spark RDD can be specialized to work like this, although it's not ideal

The [Python Bolt](http://bolt-project.org/docs/spark-overview.html) built a successful Python array on top of Spark using the key / value idea.

So if ddR hopes to become an interface from these systems to R then it makes sense to organize the driver code around these two large use cases.