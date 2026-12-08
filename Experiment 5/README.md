# Experiment 5: MapReduce (Python + Hadoop Streaming)

```bash
mkdir -p ~/mr_py && cd ~/mr_py
cat > test.txt << 'EOF'
This is first lab
This is first program
EOF

hdfs dfs -mkdir -p /mr_in
hdfs dfs -put -f test.txt /mr_in/
hdfs dfs -cat /mr_in/test.txt

cat > mapper.py << 'EOF'
import sys
for line in sys.stdin:
    for w in line.split():
        print("%s\t1" % w)
EOF

cat > reducer.py << 'EOF'
import sys
d = {}
for line in sys.stdin:
    k, v = line.strip().split("\t")
    d[k] = d.get(k, 0) + int(v)
for k in sorted(d):
    print("%s\t%d" % (k, d[k]))
EOF

cat test.txt | python mapper.py | sort | python reducer.py

hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar \
  -files mapper.py,reducer.py \
  -mapper "python mapper.py" \
  -reducer "python reducer.py" \
  -input /mr_in/test.txt \
  -output /mr_out_py
hdfs dfs -ls /mr_out_py
hdfs dfs -cat /mr_out_py/part-*

cat > char_mapper.py << 'EOF'
import sys
for line in sys.stdin:
    for c in line.strip():
        if c != " ": print("%s\t1" % c)
EOF

hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar \
  -files char_mapper.py,reducer.py \
  -mapper "python char_mapper.py" \
  -reducer "python reducer.py" \
  -input /mr_in/test.txt \
  -output /mr_out_py_cc
hdfs dfs -cat /mr_out_py_cc/part-*
```
