# Objectives
In this page we will discuss how to run common experiments that exist in scripted form, as well as how to
create our own scripted experiments.

# Scripted Experiments
We often need to repeat the same experiment multiple times.
We may want to compare the performance of different DBs, different configurations of the same DB, or different versions of a DB.
A scripted experiment is nothing but the steps of a commonly run experiment captured as a YAML file.
This allows us to run that experiment multiple times in a repeatable way.

# Scripted Experiments Demo
The scenario that we walked through in the [Quick Start Example](Quick-Start-Example) exists as a script.
The script file is: ``scripted-experiments/ex0-demo/script.yaml``.

Every script needs some mandatory parameters to run, such as the DB URL. These are provided in a ``values.yaml``. 
We can also use the ``values.yaml`` file to override some of the default parameters that are used by the script.

To run the demo script, first create a ``values.yaml`` file. Refer to the sample file ``scripted-experiments/ex0-demo/values.yaml``.
If you are running the Shell in a container, you will have to copy the file into the container using the ``docker cp`` command.

We can now run the demo script as follows:

```
diligent » experiment run-script --values-file scripted-experiments/ex00-demo/values.yaml scripted-experiments/ex00-demo/script.yaml
Running benchmark: scripting-demo
Dry run: false
Continue on error: false
General information:
        Version: 0.0.0
        Question: What is the difference in write performance caused by introducing a unique secondary index
        Description: We run two jobs. First job inserts records into a table with only a PK index. The second job
inserts records into a table with a unique secondary index (in addition to the PK index).
The difference in performance between the two jobs answers our question.


Environment:
        dbDriver: mysql
        dbUrl: tester:password@tcp(dbhost)/diligent
        minionCount: 2

Params:
        concurrency: 5
        coolDownDuration: 10s
        numRecs: 1000
        recSize: 2048

Starting Setup Phase:
Executing SQL commands:
>> sql DROP TABLE IF EXISTS tbaseline;
>> sql CREATE TABLE tbaseline
(
pk        varchar(32)    NOT NULL,
uniq      varchar(32)    NOT NULL,
small_grp varchar(32)    NOT NULL,
large_grp varchar(32)    NOT NULL,
fixed_val varchar(32)    NOT NULL,
seq_num   int            NOT NULL,
ts        timestamp      NOT NULL DEFAULT CURRENT_TIMESTAMP,
payload   varchar(10240) NOT NULL,
PRIMARY KEY (pk)
);

>> sql DROP TABLE IF EXISTS tindexed;
>> sql CREATE TABLE tindexed
(
pk        varchar(32)    NOT NULL,
uniq      varchar(32)    NOT NULL,
small_grp varchar(32)    NOT NULL,
large_grp varchar(32)    NOT NULL,
fixed_val varchar(32)    NOT NULL,
seq_num   int            NOT NULL,
ts        timestamp      NOT NULL DEFAULT CURRENT_TIMESTAMP,
payload   varchar(10240) NOT NULL,
PRIMARY KEY (pk),
UNIQUE KEY idx_uniq (uniq)
);

Executing Diligent commands:
>> dataspec create --skip-if-exists --num-recs 1000 --rec-size 2048 scripting-demo.data
Checking for existing dataspec file...
Was unable to find or load any existing dataspec file, will create new file
Creating dataspec...
name: scripting-demo.data.json
num-recs: 1000
rec-size: 2048
Done!
>> minion await-count 2
Waiting till boss has 2 live minions. Wait timeout=30m0s
Boss is reporting 2 live minions
Setup Phase Completed.

Starting Execution Phase:
Executing Diligent commands:
>> experiment begin scripting-demo
OK [elapsed=860.946µs]
>> job prepare --name j1 --dataspec-file scripting-demo.data --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 insert tbaseline
Loading data spec from file: scripting-demo.data.json
Preparing job:
DataSpec:
        file: scripting-demo.data.json
        numRows: 1000
        recordSize: 2048
DB:
        driver: mysql
        url: tester:password@tcp(dbhost)/diligent
Workload:
        workload: insert
        table: tbaseline
        batchSize: 1
        concurrency: 5
        duration(s): 0
OK [elapsed=12.066974ms]
>> job run
OK [elapsed=3.779175ms]
>> job await-completion --cooldown 10s
Waiting for current job to end. Wait timeout=1h0m0s
.
Job has ended successfully
Waiting for cooldown period 10s
>> job prepare --name j2 --dataspec-file scripting-demo.data --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 insert tindexed
Loading data spec from file: scripting-demo.data.json
Preparing job:
DataSpec:
        file: scripting-demo.data.json
        numRows: 1000
        recordSize: 2048
DB:
        driver: mysql
        url: tester:password@tcp(dbhost)/diligent
Workload:
        workload: insert
        table: tindexed
        batchSize: 1
        concurrency: 5
        duration(s): 0
OK [elapsed=10.094801ms]
>> job run
OK [elapsed=4.837628ms]
>> job await-completion --cooldown 10s
Waiting for current job to end. Wait timeout=1h0m0s
.
Job has ended successfully
Waiting for cooldown period 10s
>> experiment end
OK [elapsed=1.160632ms]
Execution Phase Completed.

Starting Conclusion Phase:
Executing Diligent commands:
>> report experiment
Getting info about current experiment...
Experiment has stopped
experiment-name: scripting-demo
start-time     : Wed Sep 21 12:47:00 IST 2022
end-time       : Wed Sep 21 12:51:00 IST 2022
step-duration  : 10s
Getting data for panels and creating charts...
Generating and saving report...
Report saved: scripting-demo-experiment-report-2022-09-21T124923.html
Conclusion Phase Completed.
```


# Creating Your Own Scripts
Scripted experiments are just YAML files. 
You can use the demo script ``scripted-experiments/ex0-demo/script.yaml`` for creating your own scripted experiments.