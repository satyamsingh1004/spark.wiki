# Spill
* The writing of temp files to disk due to a lack of memory

## Cause
* Spill can be induced by ingesting large partitions, by unioning tables, with explode operations, by skewed joins

## Mitigation
* Decrease the size of partition by increasing the number of partitions
* Allocate a cluster with more memory
* Handle skew
