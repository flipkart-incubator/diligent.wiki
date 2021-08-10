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
This is dependent on the DB you want to use. The Diligent Minion and Shell processes must be able to connect to the DB from wherever they are running.

# Setup Diligent
## Locally With Docker
It is very easy to run Diligent locally using Docker. You will need Git, Docker and Docker Compose on the machine.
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

