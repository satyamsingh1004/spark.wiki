# Spill
* The writing of temp files to disk due to a lack of memory

## Cause
* Spill can be induced by ingesting large partitions, by unioning tables, with explode operations, by skewed joins

## Mitigation
* Decrease the size of partition by increasing the number of partitions
* Allocate a cluster with more memory
* Handle skew


# Skew
* An imbalance in the size of partitions
* Skew can induce Spill

## Mitigation
* AQE
* Salting


# Shuffle
* The act of moving data between executors (as a result of wide operations e.g. Join, Distinct, groupBy, orderBy)

## Mitigation
* Reduce network I/O by using fewer and larger workers
* Reduce the amount of data being shuffled
* Broadcast the smaller table (broadcast join) 10 mb


# Tiny file Problem

## Mitigation
* Optimize


# Directory Scanning

## Mitigation
* Register data as table






