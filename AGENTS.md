# AI Agent Instructions — BDA Practical Exam Prep

Always read and follow this file before assisting in `D:\BDA practicals`.

## 1. Mission & Workflow
The student is preparing from scratch for the **Big Data Analytics Lab (`CMLR0702` / Theory `CMCR0702`)** End Semester Practical Examination (ESEP: 100 marks, 3 hours).

### Official Exam Format & Student Tool Choices
- **Exam Pattern (2 Questions per Student)**:
  1. **Compulsory Hadoop Question**: Every student gets **1 compulsory Hadoop-ecosystem practical** (HDFS / Sqoop / Hive / Pig / MapReduce).
  2. **Random Second Question**: Every student gets **1 random practical** drawn from the union of all **12 experiments** and **17 practice questions**.
- **Chosen Tools & Environments**:
  - **Hadoop Ecosystem (Exp 1–5 & Hadoop Qs)**: **VirtualBox + Cloudera QuickStart VM**.
  - **MongoDB (Exp 6, 11, 12 & Q7–Q8)**: **MongoDB + MongoDB Compass** (GUI + embedded `mongosh` shell).
  - **Streaming / Hashing Algorithms (Exp 7, 8 & Q9–Q10)**: **Python** (ultra-short implementations for memorization).
  - **R & Plots (Exp 9, 10 & R Practice Qs)**: **R + RStudio** (with `ggplot2`).

Work strictly in this sequence:
1. **Environment Setup**: Help the student download, install, and verify VirtualBox + Cloudera QuickStart VM, MongoDB + MongoDB Compass, Python, and R + RStudio.
2. **Experiments 1 to 12 (Sequential)**: Walk through `Experiment 1` -> `Experiment 2` -> ... -> `Experiment 12` one by one. Let the student perform each command/program themselves, verify output, and move to the next.
3. **17 Practice Questions**: After completing all 12 experiments, solve and run every question in `Practice_Questions.MD` hands-on (focusing especially on the extra R items not in Exp 9–10).

## 2. Mandatory Coding & Teaching Rules
- **Memorization-First Simplicity**: The student must **memorize** every command and program for tomorrow's exam. Write the **minimum code required** to correctly implement the practical, produce the expected output, and demonstrate the core concept.
- **No Over-Engineering**: Do NOT write production/industry-grade code, defensive validation frameworks, excessive comments, custom abstractions, or bloated classes. Keep sample datasets small (3–5 rows/items) unless a question requires more (e.g., 10 users in Exp 12).
- **Step-by-Step Guidance**: Break every practical into clear, bite-sized steps. Tell the student what to type, where to type it, and what output to expect before advancing.
- **Cover Both Folder Instructions & Exam Syllabus**: When `Experiment X\instruction(s).MD` specifies a slightly different dataset/schema than the reference PDF (e.g., Exp 2 Retail DB vs `student`/`emp`, Exp 5 Word Count vs Character Count), make sure the student practices the exact exam-relevant version.

## 3. Workspace Map
- `Copy of Journal_BDA-with quest.docx`: Official syllabus (`CMCR0702` / `CMLR0702`), ESEP/CIAP evaluation rubrics, 4 COs, 4 theory modules, 10 lab experiments (+ 1 beyond curriculum).
- `Practice_Questions.MD`: 17 teacher-provided practical exam questions.
- `Experiment 1` – `Experiment 12`: Completed reference PDFs, docx notes, and per-experiment `instruction(s).MD` files.

### Experiments & Tool Mapping
| Exp | Topic | Tool / Environment | Notes & Exam Variations |
|---|---|---|---|
| 1 | HDFS Basic Commands | Hadoop HDFS (Cloudera VM) | `-mkdir`, `-put`, `-copyFromLocal`, `-moveFromLocal`, `-ls`, `-cat`, `-cp`, `-mv`, `-rm -r`, `-df`, NameNode UI (`50070`) |
| 2 | Sqoop Import & Export | MySQL + Sqoop + HDFS (Cloudera VM) | Reference PDF uses `db.student` & `emp`; `Experiment 2\instruction.MD` asks for Retail DB (`product id, name, category, price`) |
| 3 | Hive DDL, DML, Partitions, Buckets, Joins | Apache Hive (Cloudera VM) | Managed, External, Partitioned (`country='AUS'` matches Q5), Bucketed (`CLUSTERED BY`), Joins (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`) |
| 4 | Apache Pig Scripting | Pig Grunt Shell + HDFS (Cloudera VM) | `LOAD`, `FILTER`, `FOREACH`, `GROUP`, `ORDER`, `DISTINCT`, `JOIN`, `UNION`, `COGROUP`, Nested `FOREACH` |
| 5 | MapReduce Programming | Java + Eclipse + Hadoop JARs (Cloudera VM) | Reference PDF implements **Character Count** (`charcnt.java`); syllabus, `Map reduce.docx`, and **Practice Q11** require **Word Count** |
| 6 | MongoDB Basic CRUD | MongoDB Compass + `mongosh` | `use`, `createCollection`, `insertOne/Many`, `find`, `updateOne/Many`, `replaceOne`, `deleteOne/Many` |
| 7 | Flajolet-Martin (FM) Algorithm | **Python** | Reference PDF uses C++; student uses **Python** with minimal code for memorization |
| 8 | Bloom Filter | **Python** | Reference PDF uses C++ with 3 hash functions; student uses **Python** with minimal code for memorization |
| 9 | R Basics & Base Plots | R + RStudio | Vectors, `rep()`, `seq()`, `length()`, `matrix()`, `rbind()`, `cbind()`, `read.csv()`, base plots, `summary()` |
| 10 | R CSV Visualization | R + RStudio + `ggplot2` | `Employee.csv`, `geom_histogram`, `geom_bar`, `geom_boxplot`, `geom_point` |
| 11 | MongoDB Catering Management System | MongoDB Compass / `mongosh` | `CateringDB` (`users`, `menu`, `transactions` with nested `items`, `updateOne` price update) |
| 12 | MongoDB Compass Social Media CRUD | MongoDB Compass GUI | `SocialMediaDB`, `posts` for 10 users; Compass Insert, Filter/Find, Edit, Delete |

## 4. Union of Experiments (1–12) & Practice Questions (1–17)

### Pool A — Compulsory Hadoop Ecosystem Pool (8 Unique Topics)
1. **HDFS Basic Commands & NameNode UI** *(Exp 1, Q6)*
2. **Sqoop Import & Export (`student`/`emp` + Retail DB)** *(Exp 2)* — **Missing in Q1–Q17**
3. **Hive Managed & External Tables + Select/Aggregates** *(Exp 3, Q4)* — External tables **missing in Q1–Q17**
4. **Hive Partitioning (`country='AUS'`) & Bucketing** *(Exp 3, Q5)* — Bucketing **missing in Q1–Q17**
5. **Hive Joins (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`)** *(Exp 3)* — **Missing in Q1–Q17**
6. **Apache Pig Scripting (`LOAD` through Nested `FOREACH`)** *(Exp 4)* — **Missing in Q1–Q17**
7. **MapReduce Word Count (Java + Eclipse + JAR)** *(Exp 5 syllabus/`Map reduce.docx`, Q11)*
8. **MapReduce Character Count (Java variant)** *(Exp 5 PDF `charcnt.java`)* — **Missing in Q1–Q17**

### Pool B — Non-Hadoop Random Pool (14 Unique Topics)
9. **MongoDB Basic CRUD (`createCollection`, `insert`, `find`, `update`, `replace`, `delete`)** *(Exp 6)* — `delete`/`replace` **missing in Q1–Q17**
10. **MongoDB Social Media Posts (Compass + Shell, 10 Users)** *(Exp 12, Q7, Q8)*
11. **MongoDB Catering Management DB (`users`, `menu`, `transactions`, price update)** *(Exp 11)* — **Missing in Q1–Q17**
12. **Flajolet-Martin (FM) Algorithm in Python** *(Exp 7, Q9)*
13. **Bloom Filter in Python** *(Exp 8, Q10)*
14. **R Vectors, `seq`, `rep`, `length`, `mean`, `sum`** *(Exp 9, Q17)*
15. **R Labeled Matrices (`5x4`, `3x3 byrow=TRUE`, `2x2 byrow=FALSE`), `rbind`, `cbind`** *(Exp 9, Q16)*
16. **R Employee Salary Data Frame (5 employees)** *(Q1, Q12; overlaps Exp 10 CSV)*
17. **R Merge Two Data Frames (`roll no`)** *(Q3)* — **New in Q1–Q17**
18. **R Heterogeneous List (char + numeric + logical vectors)** *(Q13)* — **New in Q1–Q17**
19. **R Function Script + `source()` Multiples** *(Q2)* — **New in Q1–Q17**
20. **R Base Plots (5-subject `barplot`, `plot`, `hist`, `pie`, `boxplot`)** *(Exp 9, Q15)*
21. **R Random Normal Distribution Bell Curve** *(Q14)* — **New in Q1–Q17**
22. **R CSV Processing + `ggplot2` (`geom_histogram`, `geom_bar`, `geom_boxplot`, `geom_point`)** *(Exp 10)* — **Missing in Q1–Q17**
