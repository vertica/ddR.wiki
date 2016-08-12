**Backends** in ddR are the systems providing the distributed computing capability. Currently supported backends are the parallel package and HP's DistributedR.

**Drivers** in ddR are the objects providing the connection from a local ddR session to the Backend. They must implement methods `do_dmapply`, `do_collect`, and `get_parts`. They also must define `DListClass`, `DFrameClass`, and `DArrayClass` extending `DObject`.

