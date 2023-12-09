* Since Spark 2.3 the default value of spark.sql.join.preferSortMergeJoin has been changed to true

# Sort Merge Join
* If join keys are sortable

# Shuffle Hash Join
* If one side is small enough to build local hash map

# Broadcast Hash Join
* If one side is small enough to broadcast (default 10 MB)
* the small table is broadcasted to all the executors, and a Hash Join will be performed.