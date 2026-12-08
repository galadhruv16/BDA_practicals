# BDA_esep — Big Data Analytics End-Semester Practicals (7th Sem)

This repository contains my practice code, commands, and step-by-step Word documentation for the **Big Data Analytics Lab (`CMLR0702` / `CMCR0702`)** End-Semester Practical Examination (ESEP) in 7th Semester.

## What This Repo Contains

| Folder / File | Topic | Tools Used |
|---|---|---|
| `Experiment 1/` | HDFS Basic Commands & NameNode UI | Hadoop HDFS (Cloudera VM) |
| `Experiment 2/` | Sqoop Import & Export (MySQL ↔ HDFS) | MySQL + Sqoop (Cloudera VM) |
| `Experiment 3/` | Hive DDL, DML, Managed/External Tables, Partitions, Buckets, Joins | Apache Hive (Cloudera VM) |
| `Experiment 4/` | Apache Pig Scripting (`LOAD`, `FILTER`, `FOREACH`, `GROUP`, `JOIN`, `UNION`, `COGROUP`) | Apache Pig (Cloudera VM) |
| `Experiment 5/` | MapReduce Word Count & Character Count | Python + Hadoop Streaming (Cloudera VM) |
| `Experiment 6/` | MongoDB Basic CRUD (`insert`, `find`, `update`, `replace`, `delete`) | MongoDB + MongoDB Compass (`mongosh`) |
| `Experiment 7/` | Flajolet-Martin (FM) Algorithm | Python 3 |
| `Experiment 8/` | Bloom Filter | Python 3 |
| `Experiment 9/` | R Basics, Vectors, Matrices, Base Plots | R / RStudio |
| `Experiment 10/` | R CSV Processing & Data Visualization | R / RStudio + `ggplot2` |
| `Experiment 11/` | MongoDB Catering Management System (`CateringDB`) | MongoDB + MongoDB Compass |
| `Experiment 12/` | MongoDB Compass Social Media CRUD (10 Users) | MongoDB Compass GUI |
| `extra R questions/` | Detailed solutions & explanations for extra R practice questions (`Q1–Q3`, `Q12–Q14`, plus `Q15–Q17` index) | R / RStudio |
| `Practice_Questions.MD` | List of 17 teacher-provided practical exam questions | — |

## Requirements to Run These Experiments

1. **Hadoop Ecosystem (Experiments 1–5):**
   - **Oracle VirtualBox** + **Cloudera QuickStart VM (`5.13.0`)** (includes HDFS, YARN, MySQL, Sqoop, Hive, Pig, and Hadoop Streaming).
2. **NoSQL / MongoDB (Experiments 6, 11, 12):**
   - **MongoDB Community Server** + **MongoDB Compass** (with embedded `mongosh` shell).
3. **Streaming / Hashing Algorithms (Experiments 7–8):**
   - **Python 3** (standard library only, no external packages required).
4. **R & Visualizations (Experiments 9–10 & `extra R questions/`):**
   - **R** + **RStudio**
   - `ggplot2` package for Experiment 10 (`install.packages("ggplot2")`).
