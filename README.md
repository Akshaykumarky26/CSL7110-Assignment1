# CSL7110 Assignment 1 (Hadoop + Spark)

## Environment
- Windows 11 + WSL2 (Ubuntu 22.04)
- Hadoop 3.3.6 (pseudo-distributed)
- Java 11
- Spark (PySpark) - to be added

## Hadoop (Q1) WordCount Example
Input: /user/<user>/input/sample.txt  
Output: /user/<user>/wc_out/part-r-00000

Command:
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.6.jar wordcount /user/$(whoami)/input /user/$(whoami)/wc_out
