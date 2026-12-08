# Experiment 3: Apache Hive

```sql
cat > emp.txt << EOF
1,Aman,IT,50000
2,Riya,HR,40000
3,Raj,IT,60000
4,Neha,Sales,45000
EOF

hadoop fs -mkdir -p /hive_ext
hadoop fs -put -f emp.txt /hive_ext/

hive

CREATE DATABASE exp3db;
USE exp3db;

CREATE TABLE emp (
  id INT, name STRING,
  dept STRING, sal INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;

LOAD DATA LOCAL INPATH '/home/cloudera/emp.txt' INTO TABLE emp;
SELECT * FROM emp;
!hadoop fs -ls /user/hive/warehouse/exp3db.db/emp;

SELECT * FROM emp WHERE sal > 45000;
SELECT COUNT(*), AVG(sal), MAX(sal) FROM emp;
SELECT dept, AVG(sal) FROM emp GROUP BY dept;

CREATE EXTERNAL TABLE emp_ext (
  id INT, name STRING,
  dept STRING, sal INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/hive_ext';
SELECT * FROM emp_ext;

DROP TABLE emp_ext;
!hadoop fs -ls /hive_ext;

exit;

cat > emp_aus.txt << EOF
1,Alex,55000
2,Mia,48000
EOF
cat > emp_in.txt << EOF
3,Aman,50000
4,Raj,60000
EOF

hive
USE exp3db;

CREATE TABLE emp_part (
  id INT, name STRING, sal INT
)
PARTITIONED BY (country STRING)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;

LOAD DATA LOCAL INPATH '/home/cloudera/emp_aus.txt' INTO TABLE emp_part PARTITION (country='AUS');
LOAD DATA LOCAL INPATH '/home/cloudera/emp_in.txt' INTO TABLE emp_part PARTITION (country='IN');

SHOW PARTITIONS emp_part;
SELECT * FROM emp_part WHERE country='AUS';
!hadoop fs -ls /user/hive/warehouse/exp3db.db/emp_part;

CREATE TABLE emp_bucket (
  id INT, name STRING, sal INT
)
CLUSTERED BY (id) INTO 4 BUCKETS
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;

SET hive.enforce.bucketing = true;
INSERT OVERWRITE TABLE emp_bucket
SELECT id, name, sal FROM emp;

SELECT * FROM emp_bucket;
!hadoop fs -ls /user/hive/warehouse/exp3db.db/emp_bucket;

cat > cust.txt << EOF
1,Aman
2,Riya
3,Raj
EOF
cat > ord.txt << EOF
101,1,500
102,2,800
103,5,300
EOF

CREATE TABLE cust (cid INT, name STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
CREATE TABLE ord (oid INT, cid INT, amt INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
LOAD DATA LOCAL INPATH '/home/cloudera/cust.txt' INTO TABLE cust;
LOAD DATA LOCAL INPATH '/home/cloudera/ord.txt' INTO TABLE ord;

SELECT c.cid, c.name, o.oid, o.amt
FROM cust c JOIN ord o ON (c.cid = o.cid);

SELECT c.cid, c.name, o.oid, o.amt
FROM cust c LEFT OUTER JOIN ord o ON (c.cid = o.cid);

SELECT c.cid, c.name, o.oid, o.amt
FROM cust c RIGHT OUTER JOIN ord o ON (c.cid = o.cid);

SELECT c.cid, c.name, o.oid, o.amt
FROM cust c FULL OUTER JOIN ord o ON (c.cid = o.cid);
```
