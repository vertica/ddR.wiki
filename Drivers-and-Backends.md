**Backends** in are the systems providing the distributed computing capability. They are not objects in ddR. Currently supported backends are the parallel package and HP's DistributedR. Parallel is included as a recommended package in R, and it is the default. The backend is a global notion in ddR, so a session can use only one backend at a time.

**Drivers** are objects in ddR providing the connection from a local ddR session to the backend. They must implement methods `do_dmapply`, `do_collect`, and `get_parts`. They also must define `DListClass`, `DFrameClass`, and `DArrayClass` extending `DObject`.

Every backend requires an **init method** which returns an integer for the number of executors. This controls the level of parallelism.

R-Core's [vignette on the parallel package](https://stat.ethz.ch/R-manual/R-devel/library/parallel/doc/parallel.pdf) is a valuable reference for understanding parallel computation in R.