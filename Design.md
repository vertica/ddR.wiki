# Overview

We aim to implement an abstraction that allows the user to express operations using conventional R verbs, while computations are executed in a distributed fashion. Managing distributed computations is not trivial, however, and the optimal resource allocation depends on the problem at hand. Therefore, we also extend the R API with primitives that are specific to the distributed context.

# Abstraction

There are two layers to our abstraction. The [[darray]], [[dlist]] and [[dframe]] objects are part of the high-level, user-facing tier. Methods on those objects carry out backend-independent tasks, such as sanity checks, argument munging, etc. To carry out the work, those methods delegate to a corresponding derivative of the `Backend` class. Those derivatives are specific to the backend implementation and are abstractly constructed by the `Driver` subclass for that implementation. The user selects a backend by enabling a specific driver.

# Distributed primitives

Since we are distributing our computations, we need some way for the user to access and manipulate the mode in which the data are partitioned over the nodes of the cluster. Parameters controlling the partitioning can be passed to the data structure constructors. We also introduce the `parts()` generic for returning a (lazy) list representation of the grouping of the elements by node.