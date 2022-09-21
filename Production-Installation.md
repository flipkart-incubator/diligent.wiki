# Objectives
In the Quick Start Example, we launched Diligent Minion, Diligent Shell, Prometheus and Grafana easily using Docker Compose. Here we discuss the steps for setting up Diligent for a production-grade benchmarking exercise.

# Resource Requirements
## Compute Requirements
* **Shell** & **Boss**: Both are lightweight processes. 1 vCPU and 4GB RAM should be sufficient.
* **Minions**: The Minion processes do the hard work of generating load on the DB. 
Compute requirements depends on the concurrency and number of records in the Dataspec. 
About 4 vCPUs and 8GB RAM should be good to start with. If you need more concurrency from a single minion increase the CPU. 
On Dataspecs with larger number of rows OOM may occur. This can be addressed by increasing the amount of RAM.

## Network Requirements
* The Boss must be able to reach the Minions
* The Shell must be able to reach the Boss, Prometheus (for generating reports), and DB (for running SQL statements in scripted experiments)
* The Minions must be able to reach the DB
* The Minions must have adequate bandwidth for the load they will generate on the DB

## Storage Requirements
* None of the Diligent components use a lot of storage space
* The Shell uses the local disk for storing the dataspec files and generated reports

# Build Instructions

## Building Binaries
If you have ``go`` 1.18+ and ``make``, you can build the binaries from source:
* Clone the diligent repo
* ``cd diligent``
* ``make shell boss minion``
* The binaries will be available under the ``build`` subdirectory.

Installation involves just copying the binaries to a suitable location - there are no additional steps.

## Docker Images
We can build the docker containers locally:
* Clone the diligent repo
* ```cd diligent```
* ```make docker```

# Running The Binaries / Images
* Use ``--help`` option to see the command line options for each binary
* Refer to the [docker compose file](https://github.com/flipkart-incubator/diligent/blob/main/docker-compose.yaml) to see the commonly used options. For Boss we need to expose the port ``5710``. For Minion we need to expose the port ``5711``
* For Boss we need to expose the port ``5710``. For Minion we need to expose the port ``5711``

# Installing and Running Prometheus and Grafana
It is best to run these using docker containers. Please see the [docker compose file](https://github.com/flipkart-incubator/diligent/blob/main/docker-compose.yaml) for hints on how to do that.
* For Prometheus we need to provide the prometheus configuration file which lists the minion hosts as scrape targets
* For Grafana we need to provision the dashboard and Prometheus data source

Both of these are achieved by mounting volumes into the respective containers. The contents to be mounted are available [docker compose files directory](https://github.com/flipkart-incubator/diligent/blob/main/docker-compose-files)
