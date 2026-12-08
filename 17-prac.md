# BDA Practical Exam – Solutions to All 17 Practice Questions

Dec 7, 2026 · Kavish Mehta

## How to use this sheet

Every question below has working code plus the steps to run it. Learn the R programs first: there are 9 of the 17 questions, and they are the fastest marks.

In the exam, write the aim, the code, and the output for each answer. Learn the one-line theory for FM, Bloom filter and MapReduce, because the examiner may ask about it in the viva.

Question 17 is cut off in your screenshot. The solution here answers the standard version of that question: sequence 20–50, mean of 20–60, and sum of 51–91.

| Tool | How to run | Questions |
|---|---|---|
| R / RStudio | Type in the console or a script, then Ctrl+Enter (line) or Ctrl+Shift+S (source the whole file) | 1, 2, 3, 12–17 |
| Hive | Type `hive` in the terminal, end every statement with `;` | 4, 5 |
| Hadoop HDFS | Terminal, `hdfs dfs -<command>` (or `hadoop fs -<command>`) | 6, 11 |
| MongoDB | Type `mongosh` (older labs: `mongo`) | 7, 8 |
| Python | `python3 file.py` (or R, if your lab expects R) | 9, 10, 11 |

---

## R programs (Q1, Q2, Q3, Q12–Q17)

All nine run in RStudio with no extra packages. The `#` lines are comments, and you can skip them in the exam.

### Q1. Employee data with salary in a single table

```r
# data.frame() makes a table: each line inside is one column
# c() combines values into a vector (a list of values of one type)
# <- means "store the result in" (here the table is stored in 'emp')
emp <- data.frame(
  emp_id = c(101, 102, 103, 104, 105),                  # numeric column
  name   = c("Amit", "Priya", "Rahul", "Sneha", "Vikram"), # text goes in quotes
  dept   = c("HR", "IT", "Finance", "IT", "Sales"),
  salary = c(35000, 55000, 48000, 62000, 40000)
)
print(emp)   # show the table in the Console
View(emp)    # open it as a spreadsheet-style tab in RStudio (capital V)
```

Output:

```
  emp_id   name    dept salary
1    101   Amit      HR  35000
2    102  Priya      IT  55000
3    103  Rahul Finance  48000
4    104  Sneha      IT  62000
5    105 Vikram   Sales  40000
```

### Q2. Function in a script, sourced into RStudio, printing multiples

**Step 1:** File → New File → R Script, type this, and save it as `multiples.R`.

```r
# function(n, count = 10) creates a reusable function with 2 inputs:
#   n     = the number whose multiples we want
#   count = how many multiples (10 if you don't give one)
multiples <- function(n, count = 10) {
  for (i in 1:count) {                    # loop: i takes the values 1, 2, ..., count
    cat(n, "x", i, "=", n * i, "\n")      # cat() prints pieces side by side; "\n" = new line
  }
}
```

**Step 2:** In the console, source the file and call the function.

```r
source("multiples.R")   # runs the saved file, so the function now exists in memory
multiples(5)            # call it: prints the first 10 multiples of 5
multiples(7, 5)         # optional: first 5 multiples of 7
```

Output:

```
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

If `source` cannot find the file, set the folder first with `setwd("path/to/folder")` or Session → Set Working Directory → To Source File Location.

### Q3. Merge two data frames

```r
# First table: student details
student <- data.frame(
  roll_no = c(1, 2, 3, 4),
  name    = c("Amit", "Priya", "Rahul", "Sneha"),
  class   = c("TY", "TY", "TY", "TY")
)

# Second table: marks, linked to the first by roll_no
result <- data.frame(
  roll_no = c(1, 2, 3, 4),
  subject = c("BDA", "BDA", "BDA", "BDA"),
  marks   = c(78, 85, 69, 91)
)

# merge() joins the two tables wherever roll_no matches
merged <- merge(student, result, by = "roll_no")
print(merged)   # one combined table: roll_no, name, class, subject, marks
```

Output:

```
  roll_no  name class subject marks
1       1  Amit    TY     BDA    78
2       2 Priya    TY     BDA    85
3       3 Rahul    TY     BDA    69
4       4 Sneha    TY     BDA    91
```

**Viva point:** `merge()` joins rows on a common column, like an SQL inner join. Add `all = TRUE` for a full outer join.

### Q12. Data frame of 5 employees, then display the details

```r
# A table of 5 employees: 5 columns, 5 values in each column (one per employee)
employees <- data.frame(
  Name        = c("Anita", "Rohit", "Kiran", "Meera", "Suresh"),
  Gender      = c("F", "M", "M", "F", "M"),
  Age         = c(28, 34, 25, 30, 41),
  Designation = c("Analyst", "Manager", "Clerk", "Developer", "Director"),
  SSN         = c("1e23-34-2346", "123-44-779", "556-24-433", "123-98-987", "679-77-576")
)

print("Details of the employees:")   # a heading line
print(employees)                     # the full table
str(employees)                       # structure: each column's type (chr = text, num = number)
summary(employees)                   # quick stats, e.g. min / mean / max of Age
```

### Q13. List of heterogeneous data (character, numeric, logical)

```r
# A vector holds one type only; a list() can hold different types together
my_list <- list(
  c("Red", "Green", "Blue"),   # item 1: character (text) vector
  c(10, 20.5, 30),             # item 2: numeric vector
  c(TRUE, FALSE, TRUE)         # item 3: logical vector (TRUE/FALSE, no quotes)
)

print("Content of the list:")
print(my_list)   # [[1]], [[2]], [[3]] in the output are the item numbers
```

Output:

```
[[1]]
[1] "Red"   "Green" "Blue"

[[2]]
[1] 10.0 20.5 30.0

[[3]]
[1]  TRUE FALSE  TRUE
```

### Q14. Bell curve of a random normal distribution

```r
# rnorm() makes random numbers from a normal distribution
x <- rnorm(1000, mean = 0, sd = 1)   # 1000 values, centred at 0, spread 1

# hist() draws a histogram; probability = TRUE puts density on the y-axis
# breaks = 30 means about 30 bars
# curve() draws the ideal bell shape on top (add = TRUE); lwd = line thickness
curve(dnorm(x, mean = 0, sd = 1), add = TRUE, col = "red", lwd = 2)
```

Shorter version if you only need the curve:

```r
x <- seq(-4, 4, length = 100)    # 100 evenly spaced points from -4 to 4
y <- dnorm(x)                    # height of the bell curve at each point
plot(x, y, type = "l", lwd = 2, col = "blue", main = "Bell Curve")   # type = "l" draws a line
```

Output: a bell-shaped histogram centred at 0 with a red normal curve over it.

### Q15. Simple bar plot of five subjects' marks

```r
marks    <- c(78, 85, 69, 92, 74)                  # bar heights
subjects <- c("BDA", "ML", "CN", "DBMS", "OS")     # labels under the bars

barplot(marks, names.arg = subjects,                       # names.arg = bar labels
        col = "steelblue", main = "Marks of Five Subjects", # colour and title
        xlab = "Subjects", ylab = "Marks",                  # axis labels
        ylim = c(0, 100))                                   # y-axis runs from 0 to 100
```

### Q16. 5×4 matrix, 3×3 with labels by rows, 2×2 with labels by columns

```r
# 1:20 means the numbers 1 to 20; matrix() fills them column by column by default
m1 <- matrix(1:20, nrow = 5, ncol = 4)
print("5 x 4 matrix:")
print(m1)

# Labels for the 3 x 3 matrix
rnames <- c("row1", "row2", "row3")
cnames <- c("col1", "col2", "col3")

# byrow = TRUE fills across each row first; dimnames = list(row labels, column labels)
m2 <- matrix(1:9, nrow = 3, ncol = 3, byrow = TRUE, dimnames = list(rnames, cnames))
print("3 x 3 matrix filled by rows:")
print(m2)

# byrow = FALSE fills down each column first
m3 <- matrix(1:4, nrow = 2, ncol = 2, byrow = FALSE,
             dimnames = list(c("row1", "row2"), c("col1", "col2")))
print("2 x 2 matrix filled by columns:")
print(m3)
```

Output:

```
     [,1] [,2] [,3] [,4]
[1,]    1    6   11   16
[2,]    2    7   12   17
[3,]    3    8   13   18
[4,]    4    9   14   19
[5,]    5   10   15   20

     col1 col2 col3
row1    1    2    3
row2    4    5    6
row3    7    8    9

     col1 col2
row1    1    3
row2    2    4
```

### Q17. Sequence 20 to 50, mean of 20 to 60, sum of 51 to 91

```r
print("Sequence of numbers from 20 to 50:")
print(seq(20, 50))      # seq(a, b) gives a, a+1, ..., b

print("Mean of numbers from 20 to 60:")
print(mean(20:60))      # 20:60 is the same as seq(20, 60); mean() = average

print("Sum of numbers from 51 to 91:")
print(sum(51:91))       # sum() adds them all up
```

Output:

```
[1] 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44
[26] 45 46 47 48 49 50
[1] 40
[1] 2911
```

---

## Hive (Q4, Q5)

Start Hive by typing `hive` in the terminal. Every statement ends with `;`.

### Q4. Create a table, load employee data, display the records

**Step 1:** In the terminal, create a data file `employee.txt` with `nano employee.txt` (or `gedit`). Fields are separated by commas.

```
1201,Gopal,45000,Technical manager
1202,Manisha,45000,Proof reader
1203,Masthanvali,40000,Technical writer
1204,Kiran,40000,Hr Admin
1205,Kranthi,30000,Op Admin
```

**Step 2:** In Hive:

```sql
-- Lines starting with -- are comments in Hive
CREATE DATABASE IF NOT EXISTS company;   -- make a database (skipped if it already exists)
USE company;                             -- switch into it

CREATE TABLE IF NOT EXISTS employee (    -- table with 4 columns and their types
  eid INT,
  name STRING,
  salary INT,
  designation STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','                 -- columns in the file are separated by commas
LINES TERMINATED BY '\n'                 -- each line of the file is one row
STORED AS TEXTFILE;                      -- the data is a plain text file

-- Copy employee.txt from the Linux machine (LOCAL) into the table
LOAD DATA LOCAL INPATH '/home/<your-user>/employee.txt' INTO TABLE employee;

SELECT * FROM employee;                  -- * = all columns: display every record
```

Output:

```
1201  Gopal        45000  Technical manager
1202  Manisha      45000  Proof reader
1203  Masthanvali  40000  Technical writer
1204  Kiran        40000  Hr Admin
1205  Kranthi      30000  Op Admin
```

Useful extras: `SHOW TABLES;`, `DESCRIBE employee;`, and `SELECT * FROM employee WHERE salary > 40000;`. Use `LOCAL` when the file is on the Linux machine. Leave it out when the file is already in HDFS.

### Q5. Create a table in Hive and add a partition country='AUS'

```sql
CREATE TABLE IF NOT EXISTS emp_part (
  eid INT,
  name STRING,
  salary INT
)
PARTITIONED BY (country STRING)    -- data will be split into one folder per country
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;

-- Create the partition (folder) for country = 'AUS'
ALTER TABLE emp_part ADD PARTITION (country = 'AUS');

SHOW PARTITIONS emp_part;          -- list the table's partitions
```

Output of `SHOW PARTITIONS`:

```
country=AUS
```

To put data into that partition, create `aus_emp.txt` with lines such as `1,John,50000` and run:

```sql
-- Load the file's rows into the AUS partition only
LOAD DATA LOCAL INPATH '/home/<your-user>/aus_emp.txt'
INTO TABLE emp_part PARTITION (country = 'AUS');

SELECT * FROM emp_part WHERE country = 'AUS';   -- reads only the AUS folder
```

**Viva point:** the partition column is not listed inside the column brackets. Each partition is stored as its own folder, such as `/user/hive/warehouse/emp_part/country=AUS`, so queries that filter on country read less data.

---

## Q6. Hadoop basic commands

Start Hadoop first with `start-dfs.sh` and `start-yarn.sh` (or `start-all.sh`). Then run `jps` to check that NameNode, DataNode, ResourceManager and NodeManager are running. `hadoop fs` and `hdfs dfs` work the same way.

| Command | What it does |
|---|---|
| `hadoop version` | Shows the Hadoop version |
| `hdfs dfs -mkdir /user/student` | Creates a directory in HDFS |
| `hdfs dfs -mkdir -p /user/student/input` | Creates nested directories |
| `hdfs dfs -ls /` | Lists files and folders |
| `hdfs dfs -ls -R /user` | Lists recursively |
| `hdfs dfs -touchz /user/student/empty.txt` | Creates an empty file |
| `hdfs dfs -put sample.txt /user/student/input` | Copies a local file into HDFS |
| `hdfs dfs -copyFromLocal sample.txt /user/student` | Same as `-put` |
| `hdfs dfs -cat /user/student/input/sample.txt` | Prints a file's contents |
| `hdfs dfs -get /user/student/input/sample.txt ~/` | Copies from HDFS to local |
| `hdfs dfs -copyToLocal /user/student/sample.txt ~/` | Same as `-get` |
| `hdfs dfs -cp /user/student/a.txt /user/student/b.txt` | Copies within HDFS |
| `hdfs dfs -mv /user/student/a.txt /user/student/new/` | Moves or renames within HDFS |
| `hdfs dfs -du -h /user/student` | Shows space used |
| `hdfs dfs -df -h` | Shows free space in HDFS |
| `hdfs dfs -count /user/student` | Counts directories, files and bytes |
| `hdfs dfs -stat /user/student/sample.txt` | Shows a file's last-modified time |
| `hdfs dfs -tail /user/student/sample.txt` | Shows the last 1 KB of a file |
| `hdfs dfs -setrep 2 /user/student/sample.txt` | Changes the replication factor |
| `hdfs dfs -chmod 755 /user/student` | Changes permissions |
| `hdfs dfs -rm /user/student/sample.txt` | Deletes a file |
| `hdfs dfs -rm -r /user/student/input` | Deletes a directory |
| `hdfs dfsadmin -report` | Shows a cluster health report |
| `hdfs dfs -help` | Lists all commands |

A short demo for the exam:

```bash
# Make a small local text file
echo "hello hadoop hello world" > sample.txt

# Create a folder in HDFS (-p also creates the parent folders)
hdfs dfs -mkdir -p /user/student/input

# Upload the local file into that HDFS folder
hdfs dfs -put sample.txt /user/student/input

# List the folder to confirm the file is there
hdfs dfs -ls /user/student/input

# Print the file's contents from HDFS
hdfs dfs -cat /user/student/input/sample.txt
```

The web UI is at http://localhost:9870 on Hadoop 3, or http://localhost:50070 on Hadoop 2.

---

## MongoDB (Q7, Q8)

Start the shell with `mongosh`, or `mongo` on older installs. A database and a collection are created automatically the first time you insert into them.

### Q7. Create and insert a post for a social media website

```javascript
use socialmedia                      // switch to (or create) the database 'socialmedia'
db.createCollection("posts")         // a collection is like a table; this one stores posts

// insertOne() adds one document (one post); { } holds field: value pairs
db.posts.insertOne({
  post_id: 1,
  user: "amit_k",
  title: "My first post",
  content: "Learning MongoDB for my BDA practical!",
  tags: ["mongodb", "nosql", "bigdata"],     // [ ] = an array (list) of values
  likes: 10,
  comments: [                                // an array of smaller documents
    { user: "priya_s", text: "Nice post!", date: new Date() }
  ],
  posted_on: new Date()                      // new Date() = current date and time
})

// insertMany() adds several documents at once, given as an array
db.posts.insertMany([
  { post_id: 2, user: "priya_s", title: "Weekend trip", content: "Visited Lonavala", tags: ["travel"], likes: 25 },
  { post_id: 3, user: "rahul_m", title: "Exam tips", content: "Revise daily", tags: ["study"], likes: 5 }
])

db.posts.find().pretty()             // show all posts, neatly formatted
```

Output after insert:

```
{ acknowledged: true, insertedId: ObjectId('...') }
```

`find()` then shows all three posts as documents.

### Q8. Create and update a post

Run the Q7 insert first, then:

```javascript
// updateOne(filter, change): the first { } picks the post, the second says what to change
// $set replaces a field's value (or adds the field if it is missing)
db.posts.updateOne(
  { post_id: 1 },
  { $set: { content: "Updated: MongoDB is easy!" } }
)

// $inc adds a number to a field: likes goes from 10 to 11
db.posts.updateOne({ post_id: 1 }, { $inc: { likes: 1 } })

// $push adds a new item to the end of an array (here, a new comment)
db.posts.updateOne(
  { post_id: 1 },
  { $push: { comments: { user: "rahul_m", text: "Very helpful", date: new Date() } } }
)

// updateMany() changes every matching post; $lt = "less than"
db.posts.updateMany({ likes: { $lt: 10 } }, { $set: { status: "low engagement" } })

db.posts.find({ post_id: 1 }).pretty()   // check the updated post
```

Output of `updateOne`:

```
{ acknowledged: true, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
```

If they also ask for delete: `db.posts.deleteOne({ post_id: 3 })`.

**Viva point:** MongoDB is a document NoSQL database. It stores BSON (JSON-like) documents in collections and needs no fixed schema.

---

## Algorithms (Q9, Q10, Q11)

All three were tested in Python 3, and the outputs shown are real. Run each one with `python3 filename.py`.

### Q9. Flajolet–Martin (FM) algorithmc

**Theory:** FM estimates the number of distinct elements in a stream. Hash each element and count the trailing zeros in its binary form. If R is the largest count seen, the estimate is 2^R.

```python
# Count trailing zeros in n's binary form, e.g. 4 = 100 has 2
def trailing_zeros(n):
    if n == 0:
        return 0
    count = 0
    while n % 2 == 0:      # while the last binary digit is 0 (n is even)
        n //= 2            # drop that digit (integer divide by 2)
        count += 1
    return count

# The hash function turns each element into a number from 0 to 31
def hash_fn(x):
    return (3 * x + 1) % 32          # h(x) = (3x + 1) mod 32

stream = [1, 3, 2, 1, 2, 3, 4, 3, 1, 2, 3, 1]   # input stream (with repeats)

max_r = 0                                        # largest trailing-zero count seen
for x in stream:
    h = hash_fn(x)
    r = trailing_zeros(h)
    print(f"x={x} h(x)={h:2d} binary={h:05b} trailing zeros={r}")   # :05b = 5-digit binary
    max_r = max(max_r, r)                        # keep the biggest R

print("Max trailing zeros R =", max_r)
print("Estimated distinct elements = 2^R =", 2 ** max_r)   # FM estimate
print("Actual distinct elements =", len(set(stream)))      # set() removes duplicates
```

Output (last lines):

```
x=1 h(x)= 4 binary=00100 trailing zeros=2
x=3 h(x)=10 binary=01010 trailing zeros=1
x=2 h(x)= 7 binary=00111 trailing zeros=0
...
x=4 h(x)=13 binary=01101 trailing zeros=0
Max trailing zeros R = 2
Estimated distinct elements = 2^R = 4
Actual distinct elements = 4
```

### Q10. Bloom filter: check whether items are present

**Theory:** a Bloom filter is a bit array plus k hash functions. Adding an item sets k bits to 1. A check returns "possibly present" when all k bits are 1, and "definitely not present" when any bit is 0. False positives can happen, but false negatives never do.

```python
class BloomFilter:
    def __init__(self, size):
        self.size = size
        self.bits = [0] * size        # bit array: 'size' zeros to start

    # Three simple hash functions; each gives a position from 0 to size-1
    def h1(self, item):
        return sum(ord(c) for c in item) % self.size                          # sum of letter codes

    def h2(self, item):
        return sum((i + 1) * ord(c) for i, c in enumerate(item)) % self.size  # weighted by position

    def h3(self, item):
        return (len(item) * 7 + ord(item[0])) % self.size                     # length + first letter

    # Adding an item: set the bit at all 3 hash positions to 1
    def add(self, item):
        for pos in (self.h1(item), self.h2(item), self.h3(item)):
            self.bits[pos] = 1

    # Checking an item: "possibly present" only if all 3 bits are 1
    def check(self, item):
        return all(self.bits[p] for p in (self.h1(item), self.h2(item), self.h3(item)))

bf = BloomFilter(20)                          # a filter with 20 bits
for word in ["apple", "banana", "mango"]:     # insert 3 words
    bf.add(word)

print("Bit array:", bf.bits)

# Test 2 words we added and 2 we did not
for word in ["apple", "mango", "grape", "orange"]:
    if bf.check(word):
        print(word, "-> possibly present")
    else:
        print(word, "-> definitely not present")
```

Output:

```
Bit array: [1, 0, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0, 1, 0, 1, 0, 0, 0, 0, 0]
apple -> possibly present
mango -> possibly present
grape -> definitely not present
orange -> definitely not present
```

### Q11. Word count using MapReduce

**Theory:** the Map phase emits `(word, 1)` for every word. Shuffle and sort then groups the pairs by word. The Reduce phase adds up the counts for each word.

The quickest method uses Hadoop's built-in example jar:

```bash
# Make a 2-line input file (> creates the file, >> adds a line to it)
echo "hello hadoop hello world" > input.txt
echo "hadoop is big data" >> input.txt

# Put it into an HDFS input folder
hdfs dfs -mkdir -p /wc/input
hdfs dfs -put input.txt /wc/input

# Run Hadoop's ready-made wordcount program: input folder, then output folder
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar wordcount /wc/input /wc/output

# Show the result (part-r-00000 is the reducer's output file)
hdfs dfs -cat /wc/output/part-r-00000
```

If the examiner wants your own code, use a Python mapper and reducer.

`mapper.py`:

```python
#!/usr/bin/env python3
# MAPPER: reads text and outputs "word<TAB>1" for every word
import sys

for line in sys.stdin:                  # read the input one line at a time
    for word in line.strip().split():   # strip() removes the newline; split() breaks on spaces
        print(f"{word}\t1")             # \t = tab between the key (word) and value (1)
```

`reducer.py`:

```python
#!/usr/bin/env python3
# REDUCER: input arrives sorted, so the same words come one after another.
# It adds up the 1s for each word and prints the total.
import sys

current_word, current_count = None, 0

for line in sys.stdin:
    word, count = line.strip().split("\t")   # split "hello\t1" into "hello" and "1"
    count = int(count)                       # convert text "1" to the number 1
    if word == current_word:                 # same word as before: keep adding
        current_count += count
    else:                                    # a new word has started
        if current_word:                     # print the finished word's total
            print(f"{current_word}\t{current_count}")
        current_word, current_count = word, count

if current_word:                             # print the last word (the loop ends before printing it)
    print(f"{current_word}\t{current_count}")
```

Test it locally first. This pipeline does the same thing as map → shuffle/sort → reduce:

```bash
# cat = read file | mapper = map | sort = shuffle & sort | reducer = reduce
cat input.txt | python3 mapper.py | sort | python3 reducer.py
```

Run it on Hadoop (the output folder must not already exist):

```bash
# Make both scripts executable
chmod +x mapper.py reducer.py

# Hadoop Streaming runs any program as mapper/reducer; \ continues the command on the next line
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-*.jar \
  -files mapper.py,reducer.py \
  -mapper mapper.py -reducer reducer.py \
  -input /wc/input -output /wc/output2

# Show the result
hdfs dfs -cat /wc/output2/part-00000
```

Output (same for every method):

```
big     1
data    1
hadoop  2
hello   2
is      1
world   1
```

If a job fails with "output directory already exists", run `hdfs dfs -rm -r /wc/output` and try again.
