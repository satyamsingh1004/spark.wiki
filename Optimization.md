* Do not use Repartition, rather than use Coalesce or Shuffle partition count
* DistinctCount, rather use approxCountDistinct()

# Skew
* Salt the skewed column with a random number
![image](https://github.com/satyamsingh1004/spark/assets/18613788/0b6656ac-a0cc-426f-8c88-5640a33faf48)
