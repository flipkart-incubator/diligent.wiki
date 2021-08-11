Welcome to the Diligent wiki!

Diligent is a tool we created at Flipkart for generating workloads for our SQL databases that enables us to answer specific questions about the performance of the database.

Diligent provides the following key capabilities:
- **Predefined SQL Workloads**: Diligent provides a set of predefined workloads. There are workloads for each of the for main SQL DML operations: ```insert```, ```select```, ```update```, ```delete```. For each DML operation Diligent provides workloads that operate with and without transactions. For select there are variants for lookup by primary key and and lookup by secondary key.
- **Study the Impact of Indexes**: Diligent can run workloads on different tables. By defining creating similar tables that differ in the index definitions, we can study the impact of adding / removing indexes. By using the variants of the select workload we can study the impact of using indexes on the read path.
- **Study the Impact of Transactions**: Diligent has workloads that issue individual statements, and those that issue multiple statements in a transaction. The number of statements in a transaction can be specified at runtime. This enables us to study the impact of executing statements with and without transactions, and also the impact of the number of statements in a transaction.
- **Study the Impact of Row Size**: Diligent allows us to specify the number of rows in the dataset and the size of each row. We can set the row size to simulate the workload of a particular application we have in mind. We can run multiple experiments with different row sizes to study the impact of row size.
- **Horizontal Scalability**
- **Metrics in Grafana**
- **Large datasets**
- **Repeatability**