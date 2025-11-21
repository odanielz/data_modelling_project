# Data Modelling and ETL Project
This involves a practical exercise designed to evaluate your skills
in data modeling, ETL, big data processing, and database optimization.
## Assignment Overview
The goal of this exercise is to assess your ability to:
<br> i. Design efficient data models for both analytical and operational needs.
<br> ii. Implement ETL processes to load and transform data.
<br> iii. Work with large datasets using big data frameworks (e.g Hadoop, Spark).
<br> iV. Optimize database performance and ensure data integrity.
## Assignment Details
You will be provided with two datasets:
1. Float Data: This dataset contains staffing and allocation information for projects,
including details like team member name, project name, role, estimated hours, and
project dates.
2. ClickUp Data: This dataset contains task and time tracking information, including details
like team member name, task name, project name, date, hours logged, and billable
hours.
## Your tasks are:
### 1. Data Warehousing & ETL Process
Task: Design a data warehouse schema that can handle these datasets and support both
reporting and operational needs.
#### Instructions:
<br> i. Create a dimensional model for the data (star schema).
<br> ii. Implement an ETL process to load the datasets into your schema. You may use any
tool or language (SQL, Python, Apache Airflow, etc.).
<br> iii. Ensure data integrity and cleanliness throughout the process.
#### Deliverables:
<br> i. A detailed explanation of your data warehouse design.
<br> ii. ETL scripts or processes used to load the data.
<br> iii. A description of how you ensure data integrity and cleanliness.
### 2. Database Query Optimization
#### Task:
In the below pre-written SQL query that operates on a complex dataset provided to you.
Your job is to optimize the query for performance.
SELECT
c.Name,
f.Role,
SUM(c.hours) AS Total_Tracked_Hours
SUM(f.Estimed Hours) AS Total_Allocated_Hours,
Date
FROM
ClickUp c
JOIN
Float f on c.Name = f.Name
GROUP BY
c.Name, f.Role
HAVING
SUM(c.hours) > 100
ORDER BY
Total_Allocated_Hours DESC;
#### Instructions:
<br> i. Analyze and refactor the query for efficiency.
<br> ii. Implement indexing, partitioning, or other techniques as needed.
<br> iii. Provide a brief explanation of the steps you took, and the performance improvements
achieved.
#### Deliverables:
<br> i. The optimized SQL query.
<br> ii. A description of the optimization steps and their impact.
### 3. Big Data Processing with Spark or Hive
#### Task:
Using either Apache Spark or Hive, process and analyze a large dataset of your choice
(e.g any task log records of over 20 million).
#### Instructions:
<br> i. Perform a transformation on the dataset (e.g., aggregating hours logged by project).
<br> ii. Ensure scalability and efficient processing of large volumes of data.
#### Deliverables:
<br> i. The code used to process the data in Spark or Hive.
<br> ii. An explanation of your approach and the performance considerations.
### 4. Data Modeling Techniques
Task: Using the provided datasets, design data models for both analytical and operational
purposes.
#### Instructions:
<br> i. Create both a dimensional model (for analytical purposes) and an entity-relationship
model (for operational use)
<br> ii. Explain why you chose this model and how it addresses operational needs.
#### Deliverables:
<br> i. The data model diagram.
<br> ii. A brief report explaining your design decisions.
## Submission
Please submit your ETL scripts, SQL queries, diagrams, and any related files within one week.
Share any code in a GitHub repository, Jupyter notebook, or equivalent and screenshots of
your process and output can also be helpful.
Any written explanations or reports should be submitted as a Google Document
