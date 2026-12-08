# Experiment 2: Apache Sqoop Import & Export

```bash
mysql -u root -pcloudera

CREATE DATABASE retail;
USE retail;

CREATE TABLE products1 (
  product_id INT PRIMARY KEY,
  name VARCHAR(30),
  category VARCHAR(20),
  price INT
);
INSERT INTO products1 VALUES
(1,'Laptop','Electronics',50000),
(2,'Mouse','Electronics',500),
(3,'Chair','Furniture',3000);

CREATE TABLE products2 (
  product_id INT PRIMARY KEY,
  name VARCHAR(30),
  category VARCHAR(20),
  price INT
);
INSERT INTO products2 VALUES
(4,'Desk','Furniture',7000),
(5,'Notebook','Stationery',100);

SELECT * FROM products1;
SELECT * FROM products2;
exit;

sqoop list-tables --connect jdbc:mysql://quickstart:3306/retail --username root --password cloudera

sqoop import --connect jdbc:mysql://quickstart:3306/retail --username root --password cloudera --table products1

sqoop import --connect jdbc:mysql://quickstart:3306/retail --username root --password cloudera --table products2

hadoop fs -ls /user/cloudera/products1
hadoop fs -cat /user/cloudera/products1/part-m-*
hadoop fs -cat /user/cloudera/products2/part-m-*

echo "101,Keyboard,Electronics,1200" > prod_export.txt
echo "102,Lamp,Furniture,800" >> prod_export.txt
cat prod_export.txt

hadoop fs -mkdir /user/cloudera/export_data
hadoop fs -copyFromLocal prod_export.txt /user/cloudera/export_data

mysql -u root -pcloudera
USE retail;
CREATE TABLE exported_products (
  product_id INT,
  name VARCHAR(30),
  category VARCHAR(20),
  price INT
);
exit;

sqoop export --connect jdbc:mysql://quickstart:3306/retail --username root --password cloudera --table exported_products --export-dir /user/cloudera/export_data

mysql -u root -pcloudera
USE retail;
SELECT * FROM exported_products;
exit;
```
