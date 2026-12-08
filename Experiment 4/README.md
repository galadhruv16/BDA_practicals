# Experiment 4: Apache Pig

```pig
cat > student.csv << EOF
101,Akash,IT,85
102,Neha,CS,92
103,Rahul,IT,78
104,Priya,CS,88
105,Amit,EXTC,75
EOF

cat > a.csv << EOF
101,Akash
102,Neha
EOF
cat > b.csv << EOF
102,Neha
103,Rahul
EOF
cat > marks.csv << EOF
101,85
102,92
103,78
EOF

hdfs dfs -mkdir -p /pig_data
hdfs dfs -put -f student.csv a.csv b.csv marks.csv /pig_data/
hdfs dfs -ls /pig_data

pig

students = LOAD '/pig_data/student.csv'
  USING PigStorage(',')
  AS (sid:int, name:chararray, dept:chararray, marks:int);
DUMP students;

high = FILTER students BY marks > 80;
DUMP high;

proj = FOREACH students GENERATE name, marks;
DUMP proj;

sorted = ORDER students BY marks DESC;
DUMP sorted;
top2 = LIMIT sorted 2;
DUMP top2;

uniq = DISTINCT students;
DUMP uniq;

grp_all = GROUP students ALL;
stats = FOREACH grp_all GENERATE
  COUNT(students), AVG(students.marks),
  MAX(students.marks), MIN(students.marks);
DUMP stats;

dept_grp = GROUP students BY dept;
DUMP dept_grp;

dept_stats = FOREACH dept_grp GENERATE
  group AS dept, COUNT(students) AS cnt,
  AVG(students.marks) AS avg_m, MAX(students.marks) AS max_m;
DUMP dept_stats;

A = LOAD '/pig_data/a.csv' USING PigStorage(',') AS (id:int, name:chararray);
B = LOAD '/pig_data/b.csv' USING PigStorage(',') AS (id:int, name:chararray);
M = LOAD '/pig_data/marks.csv' USING PigStorage(',') AS (id:int, marks:int);

joined = JOIN A BY id, M BY id;
DUMP joined;

unioned = UNION A, B;
DUMP unioned;

common = COGROUP A BY id, B BY id;
inter = FILTER common BY COUNT(A) > 0 AND COUNT(B) > 0;
DUMP inter;

top_dept = FOREACH dept_grp {
  s = ORDER students BY marks DESC;
  t = LIMIT s 1;
  GENERATE group AS dept, FLATTEN(t);
};
DUMP top_dept;

STORE high INTO '/pig_out/high_marks' USING PigStorage(',');
fs -cat /pig_out/high_marks/part-*;
quit;
```
