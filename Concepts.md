# Architecture
Diligent consists of three main components: Minions, Boss and Shell
- **Minions**: We can setup Diligent with one or more Minion nodes. These simulate application nodes. They connect to the DB and execute SQL operations on the DB according to the specified workload.
- **Boss**: A diligent cluster has one Boss node. Minions register with the Boss on startup. The boss coordinates the execution of workload jobs on the available set of minions. 
- **Shell**: Provides a CLI interface to issue commands to a diligent cluster. It be used both interactively and non-interactively. This is the main user interface for using Diligent. 

Additionally to view the metrics, we need to use [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/)

[[diligent-architecture.png]]

# Diligent Schema
Diligent simulates application workload on the DB by reading / writing data to a table. The table is expected to have the following columns:

```
CREATE TABLE baseline
(
    pk        varchar(32),
    uniq      varchar(32),
    small_grp varchar(32),
    large_grp varchar(32),
    fixed_val varchar(32),
    seq_num   int,
    ts        timestamp,
    payload   varchar(10240),
    PRIMARY KEY (pk)
);
```

The column names and their types must be as above.
We have the freedom to:
- Give any name to the table (diligent workload runs take the table name as a parameter)
- Create the table under any logical database (we can specify the logical database while connecting to the DB)
- Define required indexes on the columns (depending on the conditions we want to simulate)

One of the recipes for using Diligent is to create more than one table, and define the indexes differently. This way we can study how indexing affects the performance of the same workload.

See the [sql](https://github.com/flipkart-incubator/diligent/tree/main/sql) directory in the source code for some sample schemas.

# Understanding The Schema
The columns in the Diligent schema, and the way Diligent fills them, represents situations that commonly arise in real-life applications:
- **pk: Primary Key**
    - Diligent fills this column with unique string values. 
    - It acts as the primary key.
- **uniq: Unique Key**
    - Diligent fills this column with unique string values. 
    - It represents situations where a row has a unique secondary key. 
    - Depending on the conditions we want to simulate, we can define a unique secondary index on this column.
- **small_grp: Small Group Key**
    - Diligent fills this column with non-unique string values. The value will be the same for a small number of rows (~10). 
    - It represents situations where a small number of rows have the same value in a particular column.
    - Depending on the conditions we want to simulate, we can define a non-unique secondary index on this column.
- **large_grp: Large Group Key**
    - Diligent fills this column with non-unique string values. The value will be the same for a larger number of rows (~10,000). 
    - It represents situations where a large number of rows have the same value in a particular column.
    - Depending on the conditions we want to simulate, we can define a non-unique secondary index on this column.
- **fixed_val: Fixed Value**
    - Diligent fills this column with a constant string value.
    - It represents situations where all / almost all rows have the same value in a particular column.
    - Depending on the conditions we want to simulate, we can define a non-unique secondary index on this column.
- **seq_num: Sequence Number**
    - Diligent fills this column with incrementing integers.
    - It represents situations where applications use incrementing numbers for a field.
    - Depending on the conditions we want to simulate, we can define a non-unique secondary index on this column.
- **ts: Timestamp**
    - Diligent fills this column with the current timestamp.
    - It represents situations where applications use a timestamp field that is updated with current time.
    - Depending on the conditions we want to simulate, we can define a non-unique secondary index on this column.
- **payload: Payload**
    - Diligent fills this column with a large random string.
    - It represents a non-indexed payload.
    - We can use diligent to simulate workloads with different row sizes. Diligent changes the length of the payload so that the total size of the row is approximately as asked.
    - The payload column is not meant to be indexed
    - The size of the payload column can be increased if we want to simulate records with > 10K bytes length.


# Dataspecs
To use Diligent, we need to need to create a Dataspec. Dataspec contains information that allows Diligent to repeatably generate the same set of primary and secondary keys for the specified number of records. 

A Dataspec is created from two main inputs:
- Total number of records
- Approx size of each record

The Dataspec is saved as a file and can be reused any number of times.
- We can use the same Dataspec again and again to populate multiple tables with the same data (primary and secondary indexes).
- We can use the same Dataspec to read, update, delete data from an already populated table.

The Dataspec has a compact representation. A Dataspec for 1 Billion rows takes just a few MBs.

Not all fields in the Diligent schema is exactly repeatable. The sequence number, timestamp and payload columns are freshly generated each time and are not deterministic.

Dataspecs can be created, examined and used through the Diligent Shell.

# Workloads
Diligent provides the following SQL workloads:

- **insert**
    - Inserts records into the specified table in random order by primary key.
    - Does not use transactions.
    - The workload will stop when all the records as specified in the Dataspec have been inserted.
    - The table should be either empty to start with, or may be pre-populated with records from another Dataspec (the probability of key clashes between two different Dataspecs is very low).
- **insert-txn**
    - Same as insert workload above, except that it uses transaction.
    - B records are inserted in one transaction, where B is the batch-size specified while running the workload
- **select-pk**
    - Selects records from the specified table by primary key, in random order by primary key.
    - Does not use transactions.
    - The workload runs continuously and does not stop unless explicitly stopped.
    - The table should be pre-populated with records from the same Dataspec
- **select-pk-txn**
    - Same as select-pk workload above, except that it uses transactions.
    - B records are selected in one transaction, where B is the batch-size specified while running the workload
- **select-uk**
    - Similar to select-pk, except that records are looked up by the uniq column (unique secondary key).
- **select-uk-txn**
    - Similar to select-pk-txn, except that records are looked up by the uniq column (unique secondary key).
- **update**
    - Updates the payload field of records in the specified table after looking up by primary key, in random order by primary key.
    - Does not use transactions.
    - The workload runs continuously and does not stop unless explicitly stopped.
    - The table should be pre-populated with records from the same Dataspec.
- **update-txn**
    - Same as update workload above, except that it uses transactions.
    - B records are updated in one transaction, where B is the batch-size specified while running the workload
- **delete**
    - Deletes records from the specified table in random order by primary key.
    - Does not use transactions.
    - The workload will stop when all the records as specified in the Dataspec have been deleted.
    - The table should be pre-populated with records from the same Dataspec.
- **delete-txn**
    - Same as delete workload above, except that it uses transactions.
    - B records are deleted in one transaction, where B is the batch-size specified while running the workload

# Jobs
A Job is one run of a workload on the DB. To run a Job we need specify the Dataspec to be used, the workload to run, and the DB connection details.
