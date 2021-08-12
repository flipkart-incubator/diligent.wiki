# Objectives
In this page we will walk through the steps for using Diligent to answer the following question: "What is the difference in write performance caused by introducing a unique secondary index"

# Overview
Use of Diligent to study the performance of a DB involves the following steps at a high level:
1. Setup the DB
    - Install the DB software, on appropriate machines with appropriate configuration
    - Create one or more tables with the Diligent schema
    - Create test users
2. Setup Diligent
    - Setup one or more Diligent Minions
    - Setup the Diligent Shell
    - Setup monitoring (Prometheus and Grafana)
3. Prepare Diligent
    - Define a Dataspec
    - Add the Minions
    - Connect to DB
    - Load the Dataspec
4. Run workloads
5. Analyse performance data

# Setup The DB
## Install the DB Software
This is dependent on the DB you want to use. The Diligent Minion and Shell processes must be able to connect to the DB from wherever they are running.

## Create Diligent Schema
To answer our question we will use two tables - a ``baseline`` table and an ``experiment`` table. Both tables must have the columns required by Diligent, but we can define the indexes differently.
- The ``baseline`` table will have only the primary key defined on the ``pk`` column. 
- The ``experiment`` table will additionally define a unique secondary index on the ``uniq`` column

We use the following SQL commands:

```
CREATE DATABASE diligent;
USE diligent;

CREATE TABLE baseline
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

CREATE TABLE experiment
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

**SECURITY WARNING**: The below SQL commands for creating a user and granting permissions is illustrative. Weak passwords and credentials can allow malicious agents to gain access to your DB. Please modify as required by the security policies in your organisation.

```
CREATE USER 'tester'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON diligent . * TO 'tester'@'localhost';
CREATE USER 'tester'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON diligent . * TO 'tester'@'%';
FLUSH PRIVILEGES;
```

# Setup Diligent
It is very easy to get started with Diligent by running all the processes locally using Docker. We will use that method here for simplicity. You will need Git, Docker and Docker Compose on the machine.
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
$ docker-compose up
```
**NOTE:** Docker desktop includes Docker Compose as ```docker compose```. So depending on your docker setup, use either ```docker-compose``` or ```docker compose``` as appropriate. In the examples here we will continue to use ```docker-compose```.

The docker-compose up command will locally build the Docker images for Diligent Minion and Shell. It will pull the Prometheus and Grafana docker images. It will then launch four docker containers - one Minion, one Shell, one Prometheus and one Grafana.

3. Check launched containers. In another terminal, we can use the ```docker-compose ps``` command to check the containers which have been launched. Your output should be similar to the one below, showing 4 running containers:
```
$ docker-compose ps
        Name                       Command               State                                   Ports
---------------------------------------------------------------------------------------------------------------------------------------
diligent_grafana_1      /run.sh                          Up      0.0.0.0:3000->3000/tcp,:::3000->3000/tcp
diligent_minion0_1      /diligent/minion                 Up      0.0.0.0:2112->2112/tcp,:::2112->2112/tcp,
                                                                 0.0.0.0:9119->9119/tcp,:::9119->9119/tcp
diligent_prometheus_1   /bin/prometheus --config.f ...   Up      0.0.0.0:9090->9090/tcp,:::9090->9090/tcp
diligent_shell_1        /diligent/shell                  Up```
```

4. Attach to the interactive Diligent Shell so that we can start using Diligent. In the output above we can see that the name of the container is ```diligent_shell_1```. Please change the command below if the name on your system is different. Press enter after issuing the command and you should see the diligent interactive prompt ```diligent »```

```
$ docker attach diligent_shell_1
diligent »
```

The diligent interactive shell comes with help, auto complete and command history. It is powered by [Grumble](https://github.com/desertbit/grumble)

```
diligent » help

Diligent: A SQL load runner

Commands:
  clear         clear the screen
  dataspec, ds  work with dataspecs
  db            manage database connections
  exit          exit the shell
  help          use 'help [command]' for command help
  minion, min   manage diligent minions
  workload, wl  run workloads
```

# Prepare Diligent
## Define a Dataspec
Lets say we want to run our test on a table with 1 million rows, each of approx 2KB size. We create a Dataspec as follows:
```
diligent » dataspec create --num-recs 1000000 --rec-size 2048 1m2k
Creating dataspec...
name: 1m2k
num-recs: 1000000
rec-size: 2048
Done!
```

```1m2k``` is the name we give to the Dataspec. We can use any meaningful name as long as it is a valid file name. The Dataspec is now saved as a .json file locally wherever the Diligent Shell is running.

## Add Minions
We need to register the minions with the shell. When we issue commands in the shell to load datasets, connect to DB, run workloads, the shell issues them on all the currently registered minions.

```
diligent » minion add minion0:9119
diligent » minion show
minion0:9119: OK
Successful on 1/1 minions
```
The minion add command takes the ```host:port``` where the minion is running. The host for the Minion when launched with Docker Compose is ```minon0```, and the default port for Minions is ```9119```

## Connect to DB
Now we instruct the Minons to connect to the DB. The URL passed to the ```db conn``` command must be of the form ```<user>:<pass>@tcp(<host>[:port])/<db>```

**SECURITY WARNING: The credentials used in Diligent ```db conn``` command ARE EXPOSED IN PLAIN TEXT. The credentials may be logged, and is sent to the minions in plain-text. It is recommended to use Diligent on a test database which does not have any security implications if credentials are compromised.**

Assuming that the DB is running on host ```dbhost```, we issue the following command.

```
diligent » db conn -d mysql tester:password@tcp(dbhost)/diligent
Connecting to database locally...
Local connection successful!
Asking minions to connect...
minion0:9119: OK
Successful on 1/1 minions
```

## Load Dataspec
Next, we load the Dataspec that we had defined earlier. Loading the Dataspec sends it to all the registered minions. This equips the minions to be able to run a workload, where the data is as specified in the Dataspec.

```
diligent » dataspec load 1m2k
Loading data spec from file: 1m2k.json
minion0:9119: OK
Successful on 1/1 minions
```

# Run Workloads And Observe Performance
For our example, we will run an insert workload first on the ```baseline``` table and then on the ```experiment``` table, and examine the latencies in Grafana.

1. Run the insert workload (without transactions) with a concurrency of 5 on the ```baseline``` table:

```
diligent » workload run -c 5 insert baseline
Running workload: insert
    dataspec: 1m2k.json
    numRows: 1000000
    recordSize: 2048
    driver: mysql
    url: tester:password@tcp(dbhost)/diligent
    table: baseline
    batchSize: 10
    concurrency: 5
    duration(s): 0
Running workload on all minions...
minion0:9119: OK
Successful on 1/1 minions
```

Once we run workoads, we can see the performance characteristics as observed by the workload in the Grafana dashboard.
You can access the Grafana dashboard on ```localhost:3000```. The Grafana default credentials are ```admin``` and ```admin```.

From the Diligent Shell we can check the status of currently running workloads using the ```workload show``` command
```
diligent » workload show
minion0:9119: Currently running workload=insert table=baseline
Successful on 1/1 minions
```
After a while:
```
diligent » workload show
minion0:9119: Finished running workload=insert table=baseline
Successful on 1/1 minions
```

If required, we can abruptly terminate a workload using the ```workload stop``` command.

2. Once the workload completes on baseline table, we pause for a couple of minutes, and then run the same insert workload with a concurrency of 5 on the ```experiment``` table:
```
diligent » workload run -c 5 insert experiment
Running workload: insert
    dataspec: 1m2k.json
    numRows: 1000000
    recordSize: 2048
    driver: mysql
    url: tester:password@tcp(dbhost)/diligent
    table: experiment
    batchSize: 10
    concurrency: 5
    duration(s): 0
Running workload on all minions...
minion0:9119: OK
Successful on 1/1 minions
```

# Analyse Performance Data
Below is a snapshot of some of the panels in the Grafana dashboard, that shows the performance observed by the runs above:

[[perf-comparison-00.png]]

We can see that the introduction of a unique secondary index has a very slight / negligible impact on the overall throughput and latencies.

Observe how the rate of insert statements is high to start with, and then decreases gradually. On a longer run with a larger number of rows we may be able to see how the values settle or oscillate periodically.

# Exploring Further
This is almost everything you need to know for using Diligent. You can now experiment with running different workloads. For example you can now compare the performance of select by primary key and select by unique secondary key by running the following two workloads:
```
workload run select-pk experiment
```
```
workload run select-uk experiment
```
Try varying the concurrency using the ```-c``` option. Try using the ```-txn``` variants of the workload to enable transactions. You can use the ```-b``` option along with transactional workloads to control the batch-size, which is the number of statements in a single transaction.

Use the ```help``` and ```-h``` option in the Diligent Shell to explore the available commands.

Also note that the commands have shorthands. For example instead of ```dataspec create ...``` we can use ```ds cr ...```, instead of ```workload run ...``` we can use ```wl run ...``` and so on.