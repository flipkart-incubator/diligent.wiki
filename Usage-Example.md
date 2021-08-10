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
3. Define a Dataspec
4. Run workloads
    - Add the Minions
    - Connect to DB
    - Load the Dataspec
    - Run workload

# Setup The DB
## Install the DB Software
This is dependent on the DB you want to use. The Diligent Minion and Shell processes must be able to connect to the DB from wherever they are running.

## Create Diligent Schema
To answer our question we will use two tables - a ``baseline`` table and an ``experiment`` table. 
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

**WARNING**: The below SQL commands for creating a user and granting permissions is illustrative. Weak passwords and credentials can allow malicious agents to gain access to your DB. Please modify as required by the security policies in your organisation.

```
CREATE USER 'tester'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . 'diligent' TO 'tester'@'localhost';
CREATE USER 'tester'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . 'diligent' TO 'tester'@'%';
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
The docker-compose up command will locally build the Docker images for Diligent Minion and Shell. It will pull the Prometheus and Grafana docker images. It will then launch four docker containers - one Minion, one Shell, one Prometheus and one Grafana.

**NOTE:** Docker desktop includes Docker Compose as ```docker compose```. So depending on your docker setup, use either ```docker-compose``` or ```docker compose``` as appropriate. In the examples here we will continue to use ```docker-compose```

3. Check launched containers
In another terminal, we can use the ```docker-compose ps``` command to check the containers which have been launched. Your output should be similar to the one below, showing 4 running containers:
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

The diligent interactive shell comes with help, auto complete and command history.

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

# Define a Dataspec
Lets say we want to run our test on a table with 100K rows, each of approx 2KB size. We create a Dataspec as follows:
```
diligent » dataspec create --num-recs 100000 --rec-size 2048 100k2k
Creating dataspec...
name: 100k2k
num-recs: 100000
rec-size: 2048
Done!
```

The Dataspec is now saved as a file locally wherever the Diligent Shell is running.

# Run Workloads
