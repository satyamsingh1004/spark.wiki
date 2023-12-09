* Since Spark 2.3 the default value of spark.sql.join.preferSortMergeJoin has been changed to true

# Sort Merge Join
* If join keys are sortable

# Shuffle Hash Join
* If one side is small enough to build local hash map
* Shuffle Hash Join is performed in two steps:
Step 1- Shuffling: The data from the Join tables are partitioned based on the Join key. It does shuffle the data across partitions to have the same Join keys of the record assigned to the corresponding partitions.
Step 2- Hash Join: A classic single node Hash Join algorithm is performed for the data on each partition.

# Broadcast Hash Join
* If one side is small enough to broadcast (default 10 MB)
* the small table is broadcasted to all the executors, and a Hash Join will be performed.
* If the broadcast side is small, BHJ can perform faster than other Join algorithms as there is no shuffling involved.
* More the number of executors, more is the broadcasting cost

