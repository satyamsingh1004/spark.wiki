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



# Schema Read
* Inferring schemas of JSON, CSV files require a full read of the file to determine data types, even if we want a subset of data
* Reading parquet file requires one time read of the schema
* Supporting schema evolution is expensive

## Mitigation
* Provide the schema
* Use Tables


# Spark Performance Troubleshooting
* Find the longest running stages
* Sort by Spills descending
* Average CPU utilization should be around 70%
* Input Partitions, Shuffle Partitions, Output Files, Skew , Spill, GC times
* Expensive SQL operations – distinct, Not In (rather use Not Exists)

![image](https://github.com/satyamsingh1004/spark/assets/18613788/c0abdc66-11e8-46c5-85cc-bb1703043764)


# Cost Optimization
* Auto stop and start of Azure VMs
* Serverless SQL warehouse
* Cluster Utilization
* Spot instances
* System Tables


# Other
* sc.setJobDescription(“description1”)








