# Experiment 1: HDFS Basic Commands

```bash
sudo jps

hadoop fs -ls /
hadoop fs -ls

hadoop fs -help ls

hadoop fs -usage ls

hadoop fs -mkdir /user/cloudera/exp1
hadoop fs -ls

echo "hello hdfs" > f1.txt
echo "second file" > f2.txt
echo "moved file" > f3.txt

hadoop fs -copyFromLocal f1.txt /user/cloudera/exp1

hadoop fs -put f2.txt /user/cloudera/exp1

hadoop fs -moveFromLocal f3.txt /user/cloudera/exp1

ls
hadoop fs -ls -R /user/cloudera

hadoop fs -cat /user/cloudera/exp1/f1.txt

hadoop fs -tail /user/cloudera/exp1/f1.txt

hadoop fs -touchz /user/cloudera/exp1/empty.txt

hadoop fs -du /user/cloudera/exp1

hadoop fs -df

hadoop fs -mkdir /user/cloudera/exp1_copy
hadoop fs -cp /user/cloudera/exp1/f1.txt /user/cloudera/exp1_copy/

hadoop fs -mv /user/cloudera/exp1/f2.txt /user/cloudera/exp1_copy/
hadoop fs -ls -R /user/cloudera

hadoop fs -get /user/cloudera/exp1/f3.txt ./f3_back.txt

hadoop fs -copyToLocal /user/cloudera/exp1_copy/f2.txt ./f2_back.txt
ls

hadoop fs -setrep -w 1 /user/cloudera/exp1/f1.txt

hadoop fs -chmod 777 /user/cloudera/exp1/f1.txt

Firefox -> http://quickstart.cloudera:50070
Utilities -> Browse the file system -> /user/cloudera/exp1

hadoop fs -rm /user/cloudera/exp1/empty.txt

hadoop fs -rm -r /user/cloudera/exp1_copy

hadoop fs -expunge
```
