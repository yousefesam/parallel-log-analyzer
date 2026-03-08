# Student Data Analysis System

## Project Overview
This project is a **Student Data Analysis System** implemented in Java to demonstrate the concepts of **Parallel Processing** using:

- Multi-Threading
- Batch Processing with Spring Batch

The system processes a large dataset of student records and generates statistics such as average grades, pass/fail counts, and top-performing students.

The goal of the project is to show how parallel processing techniques can improve performance when analyzing large datasets.

---

## Project Objectives
- Analyze a large dataset of student records.
- Apply **Multi-Threading** to process data in parallel.
- Implement **Batch Processing** using Spring Batch.
- Compare the efficiency of both approaches.

---

## Dataset
The system processes a dataset containing student information such as:

- Student ID
- Student Name
- Grades

---

## Implementation Approaches

1. Multi-Threading Approach

Steps:
1. Read the student dataset.
2. Divide the data into chunks.
3. Assign each chunk to a thread.
4. Each thread processes its data.
5. Combine results from all threads,

--

2. Batch Processing Approach (Spring Batch)

The batch job follows three main steps:

1. **ItemReader**
   - Reads student data from a CSV file.

2. **ItemProcessor**
   - Processes each student record.
   - Calculates results such as pass/fail.

3. **ItemWriter**
   - Stores processed results in a database or output file.
   
---

## Expected Output

Example analysis results: 

                            Total Students: 1000
                            Passed Students: 780
                            Failed Students: 220
                            Average Grade: 74.3
                            Highest Grade: 98

## Project Goal

The main goal of this project is to demonstrate how **parallel processing techniques** such as **Multi-Threading** and **Batch Processing** can improve the performance of data analysis applications when working with large datasets.

