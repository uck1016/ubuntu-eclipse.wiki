Big Table
* compressed, high performance, proprietary data storage built on Google File system
-column oriented indexing facilitates group operations
-timestamp (64 bit int): different versions of the element. 
-memTable-mutable whereas SST -immutable
-Big Table resides in the consistency and Partition tolerance choice of CAP theorem-that means it compromises high availability. 
Google File System:
-checkpoints
-chunk-unique id-64bit int---known as chunk handle
-2 data structures:
 logs & sorted string tables (SST)



