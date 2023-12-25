# Partition Type
  * Input
  * Output
  * Shuffle

* 
![image](https://github.com/satyamsingh1004/spark/assets/18613788/27d15ae0-0ae6-47a0-ae3e-af9afaf7a52e)


# Partition size
* Default - 128 MB
* The number of partitions in Spark executors equals sql.shuffle.partitions if there is at least one wide transformation in the ETL. If only narrow transformations are applied, the number of partitions would match the number created when reading the file.
* 

