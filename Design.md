# Overview

We aim to implement an abstraction that allows the user to express operations using conventional R verbs, while computations are executed in a distributed fashion. Managing distributed computations is not trivial, however, and the optimal resource allocation depends on the problem at hand. Therefore, we also extend the R API with primitives that are specific to the distributed context.

# Abstraction

There are two layers to our abstraction. The [[darray]], [[dlist]] and [[dframe]] objects are part of the high-level, user-facing tier. Methods on those objects carry out backend-independent tasks, such as sanity checks, argument munging, etc. To carry out the work, those methods delegate to a corresponding derivative of the `Backend` class. Those derivatives are specific to the backend implementation and are abstractly constructed by the `Driver` subclass for that implementation. The user selects a backend by enabling a specific driver.

# Distributed primitives

Since we are distributing our computations, we need some way for the user to access and manipulate the mode in which the data are partitioned over the nodes of the cluster. Parameters controlling the partitioning can be passed to the data structure constructors. We also introduce the `parts()` generic for returning a (lazy) list representation of the grouping of the elements by node.

# Internal Design

To be discussed on August 31st, 2016 meeting.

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
This complicated `do_dmapply` function then handles every possible combination of inputs and outputs inside. I also notice that for the `parallel` backend as I've rewritten it only a small portion of this function code is specific to the parallel driver:
```
    allargs <- c(list(cl = driver@cluster,
                      fun = func,
                      MoreArgs = MoreArgs,
                      RECYCLE = FALSE, SIMPLIFY = FALSE),
                 dots)
    answer <- do.call(parallel::clusterMap, allargs)
```
which is just expressing the computation in a call to `Map`.

## Alternative

ddR could be redesigned and built on the idea of lazy lower level chunks. This is similar to what Michael Kane and Bryan Lewis said in their [DSC presentation](http://slides.com/michaelkane/deck-15#/14). Below is a rough sketch of the responsibilities of the new packages. Note that the function signatures can't be exactly this, it's only to convey the general idea.

- __ddR2__ Layer used by most users
  - Requires a backend system to provide chunks.
  - Assembles chunks into distributed lists, matrices, and dataframes through `(key, chunk)` pairs.
  - Defines standard R methods (`head`, `sum`, etc.) for all distributed objects
  - Defines convenient user facing parallel apply code like `dmapply`
  - Translates high level functions into lower level `do.call(func, chunk, MoreArgs)` which can be parallelized over the chunks.
- __spark.ddR2__ More specialized layer providing direct access to the chunk from the backend system, which is Spark in this example.
  - `collect(key, obj)` returns the corresponding chunk of `obj`.
  - Evaluates `do.call(func, chunk, MoreArgs)` in parallel (or serial!) over every `chunk` in `obj`.
  - Creates new chunked objects.

The primary difference between the current system 

### Benefits

- More modular
- Maintainable
- Faster and easier to write backends
- Extendable
- Allows users access at different points for different levels of control.



