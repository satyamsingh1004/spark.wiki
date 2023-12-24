* Since Spark 2.3 the default value of spark.sql.join.preferSortMergeJoin has been changed to true

# Sort Merge Join (Default)
* If join keys are sortable
* The Sort-merge Join is the default Join and is preferred over Shuffle Hash Join.
* It has 3 phases:
Shuffle Phase: Both large tables will be repartitioned as per the Join keys across the partitions in the cluster.
Sort Phase: Sort the data within each partition parallelly.
Merge Phase: Join the sorted and partitioned data. It is merging of the dataset by iterating over the elements and joining the rows having the same value for the Join keys.
* SMJ performs better than other joins most of the time and has a very scalable approach as it does away with the overhead of hashing and does not require the entire data to fit inside the memory.

![image](https://github.com/satyamsingh1004/spark/assets/18613788/108ed2eb-dc75-4a96-8737-86004a566fac)


# Shuffle Hash Join
* If one side is small enough to build local hash map
* Shuffle Hash Join is performed in two steps:
Step 1- Shuffling: The data from the Join tables are partitioned based on the Join key. It does shuffle the data across partitions to have the same Join keys of the record assigned to the corresponding partitions.
Step 2- Hash Join: A classic single node Hash Join algorithm is performed for the data on each partition.

![image](https://github.com/satyamsingh1004/spark/assets/18613788/aa4a8b55-4f96-42f6-9169-7b64952d9a05)


# Broadcast Hash Join
* If one side is small enough to broadcast (default 10 MB)
* the small table is broadcasted to all the executors, and a Hash Join will be performed.
* If the broadcast side is small, BHJ can perform faster than other Join algorithms as there is no shuffling involved.
* More the number of executors, more is the broadcasting cost

![image](https://github.com/satyamsingh1004/spark/assets/18613788/52f59524-1086-45ac-9e8d-f7aa245c86cb)


