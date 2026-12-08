Everything is in the blocks below. I ran the R, FM, Bloom and word-count (Python) code here, and it all matches the outputs shown. The Hadoop, Hive, MySQL, MongoDB, Sqoop and Pig commands are standard, but I can't run those tools here. That's why your Cloudera drill matters more than anything else tonight.

### **0\. Create all data files first (Linux terminal)**

bash

```sh
cd ~ && mkdir -p mkbr && cd mkbr
echo "hello hadoop hello world" > sample.txt
printf "hello hadoop hello world\nhadoop is big data\n" > input.txt
cat > employee.txt << 'EOF'
1201,Gopal,45000,Technical manager
1202,Manisha,45000,Proof reader
1203,Masthanvali,40000,Technical writer
1204,Kiran,40000,Hr Admin
1205,Kranthi,30000,Op Admin
EOF
echo "1,John,50000" > aus_emp.txt
```

### **1\. HDFS (mandatory)**

Use relative paths, so everything lands in `/user/cloudera`. Run `jps` first to confirm NameNode and DataNode are up.

bash

```sh
hdfs dfs -mkdir exam                                        # make directory
hdfs dfs -mkdir exam/dir1 exam/dir2
hdfs dfs -touchz exam/dir1/empty.txt                        # create empty file
hdfs dfs -put sample.txt exam/dir1                          # local -> HDFS (put content)
echo "typed text" | hdfs dfs -put - exam/dir1/typed.txt     # write content straight into an HDFS file
hdfs dfs -appendToFile input.txt exam/dir1/sample.txt       # add content to an existing file
hdfs dfs -ls exam/dir1                                      # list
hdfs dfs -cat exam/dir1/sample.txt                          # read
hdfs dfs -cp exam/dir1/sample.txt exam/dir2                 # copy between directories
hdfs dfs -mv exam/dir1/empty.txt exam/dir1/renamed.txt      # rename
hdfs dfs -mv exam/dir1/sample.txt exam/dir2/s2.txt          # move
hdfs dfs -get exam/dir2/sample.txt ~/                       # HDFS -> local
hdfs dfs -rm exam/dir1/renamed.txt                          # remove file
hdfs dfs -rm -r exam/dir2                                   # remove directory
```

### **2\. Hive**

Start it with `hive`, and end every statement with `;`.

sql

```sql
CREATE DATABASE IF NOT EXISTS company;  USE company;
CREATE TABLE employee (eid INT, name STRING, salary INT, designation STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE;
LOAD DATA LOCAL INPATH '/home/cloudera/mkbr/employee.txt' INTO TABLE employee;
SELECT * FROM employee;
SELECT COUNT(*), SUM(salary), MAX(salary), MIN(salary), AVG(salary) FROM employee;   -- 5, 200000, 45000, 30000, 40000.0
SELECT salary, COUNT(*) FROM employee GROUP BY salary;
INSERT INTO TABLE employee VALUES (1206, 'Ravi', 35000, 'Tester');

-- Q5: partition
CREATE TABLE emp_part (eid INT, name STRING, salary INT) PARTITIONED BY (country STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE;
ALTER TABLE emp_part ADD PARTITION (country='AUS');
LOAD DATA LOCAL INPATH '/home/cloudera/mkbr/aus_emp.txt' INTO TABLE emp_part PARTITION (country='AUS');
SHOW PARTITIONS emp_part;                                   -- country=AUS
SELECT * FROM emp_part WHERE country='AUS';
```

If your username isn't `cloudera`, change `/home/cloudera` to your home path.

### **3\. MySQL**

sql

```sql
-- terminal:  mysql -u root -pcloudera
CREATE DATABASE college; USE college;
CREATE TABLE student (roll_no INT PRIMARY KEY, name VARCHAR(30), dept VARCHAR(20));
CREATE TABLE marks (roll_no INT, subject VARCHAR(20), marks INT);
INSERT INTO student VALUES (1,'Amit','CE'), (2,'Priya','CE'), (3,'Rahul','IT');
INSERT INTO marks VALUES (1,'BDA',78), (2,'BDA',85), (3,'BDA',69);
SELECT SUM(marks), MAX(marks), MIN(marks), AVG(marks) FROM marks;   -- 232, 85, 69, 77.3333
SELECT s.name, m.marks FROM student s JOIN marks m ON s.roll_no = m.roll_no;
```

### **4\. MongoDB (`mongosh`, or `mongo` on older installs)**

js

```js
use socialmedia
db.posts.insertOne({ post_id: 1, user: "amit_k", title: "My first post", content: "Learning MongoDB!",
  tags: ["mongodb","nosql"], likes: 10, comments: [ { user: "priya_s", text: "Nice post!" } ], posted_on: new Date() })
db.posts.insertMany([ { post_id: 2, user: "priya_s", title: "Weekend trip", likes: 25 },
                      { post_id: 3, user: "rahul_m", title: "Exam tips", likes: 5 } ])
db.posts.find().pretty()
db.posts.updateOne({ post_id: 1 }, { $set: { content: "Updated: MongoDB is easy!" } })
db.posts.updateOne({ post_id: 1 }, { $inc: { likes: 1 } })
db.posts.updateOne({ post_id: 1 }, { $push: { comments: { user: "rahul_m", text: "Helpful" } } })
db.posts.deleteOne({ post_id: 3 })

// Experiment 11: student marks database
use college
db.students.insertMany([
 { sid:1, name:"Amit",  dept:"CE", semester:5, subjects:[{name:"BDA",marks:78},{name:"ML",marks:82}], cgpa:8.0, attendance:88, result:"Pass" },
 { sid:2, name:"Priya", dept:"CE", semester:5, subjects:[{name:"BDA",marks:85},{name:"ML",marks:90}], cgpa:9.0, attendance:92, result:"Pass" },
 { sid:3, name:"Rahul", dept:"IT", semester:5, subjects:[{name:"BDA",marks:69},{name:"ML",marks:60}], cgpa:6.0, attendance:71, result:"Pass" },
 { sid:4, name:"Sneha", dept:"IT", semester:5, subjects:[{name:"BDA",marks:40},{name:"ML",marks:35}], cgpa:5.0, attendance:60, result:"Fail" } ])
db.students.find({ cgpa: { $gt: 7 } })
db.students.find({}, { name:1, cgpa:1, _id:0 }).sort({ cgpa: -1 })
db.students.updateOne({ sid: 4 }, { $set: { result: "Pass", cgpa: 5.5 } })
db.students.deleteOne({ sid: 3 })
db.students.aggregate([ { $group: { _id: "$dept", avgCgpa: { $avg: "$cgpa" }, total: { $sum: 1 } } } ])
```

### **5\. R (the 9 programs, verified)**

Save this as `multiples.R` for Q2, then `source("multiples.R")` in the console:

r

```
multiples <- function(n, count = 10) { for (i in 1:count) cat(n, "x", i, "=", n * i, "\n") }
```

Then the rest:

r

```
source("multiples.R"); multiples(5); multiples(7, 5)                       # Q2

emp <- data.frame(emp_id=c(101,102,103,104,105), name=c("Amit","Priya","Rahul","Sneha","Vikram"),
                  dept=c("HR","IT","Finance","IT","Sales"), salary=c(35000,55000,48000,62000,40000))
print(emp)                                                                   # Q1

student <- data.frame(roll_no=1:4, name=c("Amit","Priya","Rahul","Sneha"), class="TY")
result  <- data.frame(roll_no=1:4, subject="BDA", marks=c(78,85,69,91))
print(merge(student, result, by="roll_no"))                                  # Q3

employees <- data.frame(Name=c("Anita","Rohit","Kiran","Meera","Suresh"), Gender=c("F","M","M","F","M"),
  Age=c(28,34,25,30,41), Designation=c("Analyst","Manager","Clerk","Developer","Director"),
  SSN=c("123-34-2346","123-44-779","556-24-433","123-98-987","679-77-576"))
print(employees); str(employees); summary(employees)                         # Q12

print(list(c("Red","Green","Blue"), c(10,20.5,30), c(TRUE,FALSE,TRUE)))      # Q13

x <- rnorm(1000, mean=0, sd=1)                                               # Q14
hist(x, probability=TRUE, breaks=30, col="lightblue", main="Bell Curve")
curve(dnorm(x, mean=0, sd=1), add=TRUE, col="red", lwd=2)

barplot(c(78,85,69,92,74), names.arg=c("BDA","ML","CN","DBMS","OS"), col="steelblue",
        main="Marks of Five Subjects", xlab="Subjects", ylab="Marks", ylim=c(0,100))   # Q15

print(matrix(1:20, nrow=5, ncol=4))                                          # Q16
print(matrix(1:9, nrow=3, byrow=TRUE, dimnames=list(c("row1","row2","row3"), c("col1","col2","col3"))))
print(matrix(1:4, nrow=2, byrow=FALSE, dimnames=list(c("row1","row2"), c("col1","col2"))))

print(seq(20, 50)); print(mean(20:60)); print(sum(51:91))                    # Q17: ..., 40, 2911
```

### **6\. Word count with MapReduce**

**Fastest (built-in jar):**

bash

```sh
hdfs dfs -mkdir -p wc/input && hdfs dfs -put input.txt wc/input
hadoop jar /usr/lib/hadoop-mapreduce/hadoop-mapreduce-examples.jar wordcount wc/input wc/output
hdfs dfs -cat wc/output/part-r-00000
```

Expected: `big 1, data 1, hadoop 2, hello 2, is 1, world 1`. If the jar isn't found, run `ls /usr/lib/hadoop-mapreduce/ | grep examples`. If the job says the output folder exists, run `hdfs dfs -rm -r wc/output` and rerun.

**Your own code (Python streaming).** Create `mapper.py`:

python

```py
#!/usr/bin/env python3
import sys
for line in sys.stdin:
    for word in line.strip().split():
        print(f"{word}\t1")
```

and `reducer.py`:

python

```py
#!/usr/bin/env python3
import sys
cur, cnt = None, 0
for line in sys.stdin:
    w, c = line.strip().split("\t"); c = int(c)
    if w == cur: cnt += c
    else:
        if cur: print(f"{cur}\t{cnt}")
        cur, cnt = w, c
if cur: print(f"{cur}\t{cnt}")
```

Test locally, then run on Hadoop:

bash

```sh
cat input.txt | python3 mapper.py | sort | python3 reducer.py          # prints the 6 counts above
chmod +x mapper.py reducer.py
hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar -files mapper.py,reducer.py \
  -mapper mapper.py -reducer reducer.py -input wc/input -output wc/out2
hdfs dfs -cat wc/out2/part-00000
```

**If the examiner demands Java (Eclipse):** use the canonical program below. Export a jar and run `hadoop jar wc.jar WordCount wc/input wc/out3`.

java

```java
import java.io.IOException;
import java.util.StringTokenizer;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.*;
import org.apache.hadoop.mapreduce.*;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {
  public static class TokenizerMapper extends Mapper<Object, Text, Text, IntWritable> {
    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();
    public void map(Object key, Text value, Context context) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) { word.set(itr.nextToken()); context.write(word, one); }
    }
  }
  public static class IntSumReducer extends Reducer<Text, IntWritable, Text, IntWritable> {
    public void reduce(Text key, Iterable<IntWritable> values, Context context) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable v : values) sum += v.get();
      context.write(key, new IntWritable(sum));
    }
  }
  public static void main(String[] args) throws Exception {
    Job job = Job.getInstance(new Configuration(), "word count");
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```

Not compiled here. In Eclipse, add the Hadoop jars from `/usr/lib/hadoop` and `/usr/lib/hadoop-mapreduce` to the build path.

### **7\. Flajolet–Martin (`python3 fm.py`)**

python

```py
def tz(n):                                   # trailing zeros of binary n
    c = 0
    while n and n % 2 == 0: n //= 2; c += 1
    return c
stream = [1, 3, 2, 1, 2, 3, 4, 3, 1, 2, 3, 1]
R = 0
for x in stream:
    h = (3 * x + 1) % 32                     # hash function
    r = tz(h); R = max(R, r)
    print(f"x={x} h={h:2d} bin={h:05b} trailing zeros={r}")
print("R =", R, "| estimate 2^R =", 2 ** R, "| actual distinct =", len(set(stream)))
```

Last line: `R = 2 | estimate 2^R = 4 | actual distinct = 4`.

### **8\. Bloom filter (`python3 bloom.py`)**

python

```py
size = 20; bits = [0] * size
h1 = lambda w: sum(ord(c) for c in w) % size
h2 = lambda w: sum((i + 1) * ord(c) for i, c in enumerate(w)) % size
h3 = lambda w: (len(w) * 7 + ord(w[0])) % size
add   = lambda w: [bits.__setitem__(h(w), 1) for h in (h1, h2, h3)]
check = lambda w: all(bits[h(w)] for h in (h1, h2, h3))
for w in ["apple", "banana", "mango"]: add(w)
print("Bit array:", bits)
for w in ["apple", "mango", "grape", "orange"]:
    print(w, "-> possibly present" if check(w) else "-> definitely not present")
```

Output: bit array `[1,0,1,0,1,0,0,0,0,1,1,0,1,0,1,0,0,0,0,0]`, then apple and mango "possibly present", grape and orange "definitely not present".

### **9\. Sqoop and Pig (low priority, read only)**

bash

```sh
# Sqoop: MySQL -> HDFS, and back
sqoop list-databases --connect jdbc:mysql://localhost --username root --password cloudera
sqoop import --connect jdbc:mysql://localhost/college --username root --password cloudera \
  --table student --target-dir sqoop_student -m 1
hdfs dfs -cat sqoop_student/part-m-00000
sqoop export --connect jdbc:mysql://localhost/college --username root --password cloudera \
  --table student_copy --export-dir sqoop_student -m 1       # student_copy must already exist in MySQL
```

pig

```
-- terminal: pig -x local     (grunt shell)
A = LOAD 'employee.txt' USING PigStorage(',') AS (eid:int, name:chararray, salary:int, designation:chararray);
DUMP A;
B = FILTER A BY salary > 40000;   DUMP B;
C = GROUP A BY salary;   D = FOREACH C GENERATE group, COUNT(A);   DUMP D;
```

### **10\. Viva one-liners**

| Question | Answer |
| ----- | ----- |
| Copy vs move | `-cp` duplicates and the source stays. `-mv` relocates and the source is gone, and it is also how you rename. |
| SQL vs Hive | SQL is real-time with row-level updates. Hive (HiveQL) is batch processing over HDFS data, with schema checked on read. |
| MapReduce | A model that processes big data in parallel with Map (emit key-value pairs), Shuffle and Sort (group by key), and Reduce (aggregate). |
| 4 Hadoop components | HDFS, MapReduce, YARN, Hadoop Common. |
| Key-value pair | MapReduce's data unit, such as `(hello, 1)`. |
| Second name of combiner | **Mini-reducer** (also called a local reducer). It runs on the mapper's node and cuts network traffic. |
| NameNode vs DataNode | The NameNode holds the metadata, and the DataNodes hold the blocks (128 MB each, 3 copies). |
| Partition | Hive stores each partition as its own folder, so queries read less data. |
| NoSQL / MongoDB | Schema-free, document-based (BSON), scales horizontally. A collection is like a table and a document is like a row. |
| Sqoop | Transfers data between RDBMS (MySQL) and Hadoop, in both directions. |
| Pig | Pig Latin data-flow scripting that runs as MapReduce, with no Java needed. |
| FM algorithm | Estimates distinct elements in a stream as 2^R, where R is the maximum trailing zeros seen in the hashes. |
| Bloom filter | A bit array plus k hash functions. It can give false positives but never false negatives. |

### **Fumble list: check these first when something fails**

1. **HDFS "Permission denied":** you used `/exam` at the root. Use a relative path like `exam`.  
2. **Hive `LOAD DATA` error:** wrong file path. Run `ls` in Linux first, and use the full path.  
3. **MongoDB error:** a missing `}`, `]` or `)`. Count your brackets.  
4. **R "cannot open file":** set the folder with **Session → Set Working Directory → To Source File Location**.  
5. **MapReduce "output exists":** run `hdfs dfs -rm -r <output folder>` and rerun.  
6. **Hive aggregates feel stuck:** they take 20–60 seconds, so don't press Ctrl+C.

I can also put all of this into a single doc so you can open or print it on your PC. Say the word and I'll make it. Otherwise, start the hands-on drill in this order: HDFS → Hive \+ MySQL → MongoDB → R → word count → FM and Bloom. Paste any error text and I'll fix it.

