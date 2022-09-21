# Objectives
In this page we will walk through the steps for using Diligent to run an experiment that answers the following question: "What is the difference in write performance caused by introducing a unique secondary index"

# Overview
Use of Diligent to study the performance of a DB involves the following steps at a high level:
1. Setup The DB
    - Install the DB software, on appropriate machines with appropriate configuration
    - Create one or more tables with the Diligent schema
    - Create test users
2. Setup Diligent
    - Start the Boss, Minion, Prometheus and Grafana nodes
    - Start the Shell and check the setup
3. Run An Experiment
    - Define a Dataspec
    - Begin an experiment
    - Run one or more jobs
    - End the experiment
4. Analyse The Performance Data
    - Generate a report
    - Analyze the report

# Setup The DB
## Install the DB Software
This is dependent on the DB you want to use. The Diligent Minion and Shell processes must be able to connect to the DB from wherever they are running.

## Create Diligent Schema
To answer our question we will use two tables - ``tbaseline`` and ``tindexed``. Both tables must have the columns required by Diligent, but we can define the indexes differently.
- The ``tbaseline`` table will have only the primary key defined on the ``pk`` column. 
- The ``tindexed`` table will additionally define a unique secondary index on the ``uniq`` column

We use the following SQL commands:

```
CREATE DATABASE diligent;
USE diligent;

CREATE TABLE tbaseline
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

CREATE TABLE tindexed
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
```

## Create Test Users
We need to define the credentials that the application will use to connect to the DB. We need to give the user the permissions to operate on the diligent logical DB. 

**SECURITY WARNING-1**: The below SQL commands for creating a user and granting permissions is illustrative. 
Weak passwords and credentials can allow malicious agents to gain access to your DB. Please modify as required.

**SECURITY WARNING-2**: These credentials Diligent shell commands, and ARE EXPOSED IN PLAIN TEXT. 
The credentials may be logged, and is sent to the Minions in plain-text. 
It is recommended to use Diligent on a test database which does not have any security implications if credentials are compromised.
Alternatively, create a temporary user, and remove the user after the runs are done.
```
CREATE USER 'tester'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON diligent . * TO 'tester'@'localhost';
CREATE USER 'tester'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON diligent . * TO 'tester'@'%';
FLUSH PRIVILEGES;
```

# Setup Diligent
It is very easy to try out Diligent by running all the processes locally using Docker. We will use that method here for simplicity. You will need Git, Docker and Docker Compose on the machine.
- To setup Docker follow the instructions [here](https://docs.docker.com/engine/install/)
- To setup Docker Compose follow the instructions [here](https://docs.docker.com/compose/install/)

Once you have Git, Docker and Docker Compose available:

1. Clone the Diligent git repo
```
$ git clone https://github.com/flipkart-incubator/diligent.git
```

2. Launch required processes
```
$ cd diligent
$ docker compose up
```

The ``docker compose up`` command will locally build the Docker images for Diligent. It will pull the Prometheus and Grafana docker images. It will then launch six docker containers - two Minions, one Boss, one Shell, one Prometheus and one Grafana.

3. Check launched containers. In another terminal, we can use the ```docker compose ps``` command to check the containers which have been launched. Your output should be similar to the one below, showing 6 running containers:
```
NAME                    COMMAND                  SERVICE             STATUS              PORTS
diligent-boss-1         "/diligent/boss --lo…"   boss                running             0.0.0.0:5710->5710/tcp, :::5710->5710/tcp
diligent-grafana-1      "/run.sh"                grafana             running             0.0.0.0:3000->3000/tcp, :::3000->3000/tcp
diligent-minion0-1      "/diligent/minion --…"   minion0             running
diligent-minion1-1      "/diligent/minion --…"   minion1             running
diligent-prometheus-1   "/bin/prometheus --c…"   prometheus          running             0.0.0.0:9090->9090/tcp, :::9090->9090/tcp
diligent-shell-1        "/diligent/shell --b…"   shell               running
```

4. Attach to the interactive Diligent Shell so that we can start using Diligent. In the output above we can see that the name of the container is ```diligent-shell-1```. Please change the command below if the name on your system is different. Press enter after issuing the command and you should see the diligent interactive prompt ```diligent »```

```
$ docker attach diligent-shell-1
diligent »
```

The diligent interactive shell comes with help, auto complete and command history. It is powered by [Grumble](https://github.com/desertbit/grumble)

```
diligent » help

Diligent: Run performance experiments on your SQL DB

Commands:
  boss, bs        work with the boss
  clear           clear the screen
  dataspec, ds    work with dataspecs
  exit            exit the shell
  experiment, ex  work with experiments
  help            use 'help [command]' for command help
  job, jo         work with jobs
  minion, mi      work with minions
  report, re      work with reports
  shell, sh       work with the shell
```

## Check Connectivity With Boss
```
diligent » boss info
OK [elapsed=2.702243ms]
AppName   : diligent-boss
AppVersion: 0.0.0
CommitHash: unknown
GoVersion : go version go1.18.6 linux/amd64
BuildTime : Wed Sep 21 05:03:55 UTC 2022
Pid       : E34A3621EA54DECB
StartTime : Wed Sep 21 05:04:59 UTC 2022 (3m36s ago)
```

This shows that the Shell is able to connect with the Boss and issue commands.

## Check Minions
```
diligent » minion info
OK [elapsed=6.964956ms]
minion1:5711 : OK [version=0.0.0, pid=E3A8A8E8F8663F09, start-time=Wed Sep 21 05:04:59 UTC 2022 (4m18s ago), idle]
minion0:5711 : OK [version=0.0.0, pid=068D97DCF60E737F, start-time=Wed Sep 21 05:04:59 UTC 2022 (4m18s ago), idle]
```
This shows the minions that have registered themselves with the Boss. We can see their uptime and see that they are both idle.

# Run An Experiment

To find the answer to our question we need to carry out an experiment that runs two Jobs.
The first job will run an insert workload on the ```tbaseline``` table, which has only the primary key index.
The second job will run an identical workload on the ```tindexed``` table which has a unique index in addition to the primary key index.
The jobs will run sequentially.
Once both jobs finish, we will use the report generated by diligent to see the difference in performance between these jobs.
This will give us the answer to our question.

## Define A Dataspec
Lets say we want each of the our jobs to insert 50K rows, each of approx 2KB size. 
To do this, we need to create a Dataspec as follows:

```
diligent » dataspec create --num-recs 100000 --rec-size 2048 100k2k
Creating dataspec...
name: 100k2k.json
num-recs: 100000
rec-size: 2048
Done!
```

```100k2k``` is the name we give to the Dataspec. We can use any meaningful name as long as it is a valid file name. The Dataspec is now saved as a .json file locally wherever the Diligent Shell is running.

## Begin An Experiment
We will now inform Diligent that we are starting an Experiment. 

Diligent notes the start and end times of experiments, so that reports are generated covering the timespan for which the experiment ran. 

Starting an experiment also prevents any changes to the configuration of the Diligent cluster which may distort the test results (such as adding more minions).

An Experiment can consist of one or more Jobs.

```
diligent » experiment begin unique-index-writes
OK [elapsed=903.501µs]
```
## Run The Jobs

Running a Job in Diligent involves 3 steps
- **Preparing the Job**: This validates the Job parameters and preps the cluster to run the workload. The Minions also establish initial connectivity with the DB. If any of the Job related parameters have problems, or if the Minions cannot connect to the DB this command will fail.
- **Running the Job**: Minions start generating the workload on the DB.
- **Waiting for completion**: We wait for the Job to finish before we run the next Job or end the experiment.

We will now prepare and run the first job which will insert records into the ```tbaseline``` table:

```
diligent » job prepare --name j1 --dataspec-file 100k2k --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 insert tbaseline
Loading data spec from file: 100k2k.json
Preparing job:
DataSpec:
        file: 100k2k.json
        numRows: 100000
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
OK [elapsed=31.454969ms]
```

The DB URL passed must be of the form ```<user>:<pass>@tcp(<host>[:port])/<db>```

The Dataspec file name is the one that we had defined earlier.

On successful completion of the prepare step, we proceed to run the Job:
```
diligent » job run
OK [elapsed=4.192972ms]
```

The ``job run`` command returns immediately. It does not wait for the job to complete. We can monitor the status of the Job using the ``job info`` command.

Alternatively, we can use the ``job await-completion`` command to wait for the Job to complete.
Ideally we should also wait for a cooldown period between running two jobs. The ``job await-completion`` command accepts
a cooldown period option. It waits for the additional amount of time after detecting the end of the job.

```
diligent » job await-completion --cooldown 5m
Waiting for current job to end. Wait timeout=1h0m0s
..................................................................................................................................................................................................................
..................................................................................................................................................................................................................
...............................................................................
Job has ended successfully
Waiting for cooldown period 5m0s
```

While the Job is running, we can view the progress, and performance of the DB as observed by the Minions, in the Grafana dashboard.
You can access the Grafana dashboard on ```localhost:3000```. The Grafana default credentials are ```admin``` and ```admin```.

We now prepare and run the second job which will insert records into the ```tindexed``` table:

```
diligent » job prepare --name j2 --dataspec-file 100k2k --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 insert tindexed
Loading data spec from file: 100k2k.json
Preparing job:
DataSpec:
        file: 100k2k.json
        numRows: 100000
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
OK [elapsed=18.521328ms]
```

```
diligent » job run
OK [elapsed=3.468169ms]
```

```
diligent » job await-completion --cooldown 5m
Waiting for current job to end. Wait timeout=1h0m0s
..................................................................................................................................................................................................................
..................................................................................................................................................................................................................
..................................................................................................................................................................................................................
..........................................
Job has ended successfully
Waiting for cooldown period 5m0s
```
## End The Experiment

Now that both our jobs have completed, we mark the end of the experiment.

```
diligent » experiment end
OK [elapsed=1.505655ms]
```

# Analyze The Performance Data

## Generating A Report

We can save a report which captures the metrics observed during the experiment. This gives us a document that we can preserve and readily use for later reference.

```
diligent » report experiment
Getting info about current experiment...
Experiment has stopped
experiment-name: unique-index-writes
start-time     : Wed Sep 21 06:04:00 UTC 2022
end-time       : Wed Sep 21 06:39:00 UTC 2022
step-duration  : 10s
Getting data for panels and creating charts...
Generating and saving report...
Report saved: unique-index-writes-experiment-report-2022-09-21T063650.html
```

Note that this report file will be saved locally in the container where the shell is running.
We can copy it out of the container using the following command:

```
docker cp diligent-shell-1:/diligent/unique-index-writes-experiment-report-2022-09-21T063650.html .
```

The report derives its name from the name we gave to our experiment. The report uses the begin and end times of the experiment to determine the timespan it should cover.
Thus the experiment construct in Diligent facilitates automatic report generation, and eliminates the need for us to remember timestamps manually.

You can view this report [here](unique-index-writes-experiment-report-2022-09-21T063650.html)

## Using The Grafana Dashboard
The performance metrics are also available on the Grafana dashboard. Below is a snapshot of some of the panels in the Grafana dashboard.
Note that the metrics data in Prometheus will be lost if we destroy the container.  

[[perf-comparison-01.png]]

We can see that the introduction of a unique secondary index has a slight impact on the overall throughput and latencies. Observe how the rate of insert statements is high to start with, and then decreases gradually. On a longer run with a larger number of rows we will be able to see if the values settle and hold steady, or if we see periodic spikes in latency.

# Exploring Further
This is almost everything you need to know for using Diligent. 
You can now experiment with running different workloads. 
For example you can now compare the performance of select by primary key and select by unique secondary key by running the following two workloads:
```
experiment begin pk-vs-uk
job prepare --name j3 --dataspec-file 100k2k --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 --duration 10m select-pk tindexed
job run
job await-completion
job prepare --name j4 --dataspec-file 100k2k --db-driver mysql --db-url tester:password@tcp(dbhost)/diligent --concurrency 5 --duration 10m select-uk tindexed
job run
job await-completion
experiment end
report experiment
```
Try varying the concurrency using the ```--concurrency``` option. Try using the ```-txn``` variants of the workload to enable transactions. 
You can use the ```--batch-size``` option along with transactional workloads to control the batch-size, which is the number of statements in a single transaction.

Use the ```help``` and ```-h``` option in the Diligent Shell to explore the available commands.

Also note that the commands have shorthands. For example instead of ```dataspec create ...``` we can use ```ds cr ...```, instead of ```boss info``` we can use ```bs info``` and so on.