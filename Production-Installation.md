# Objectives
In the Quick Start Example, we launched Diligent Minion, Diligent Shell, Prometheus and Grafana easily using Docker Compose. Here we discuss the steps for setting up Diligent for a production-grade benchmarking exercise.

# Hardware Considerations
The following are indicative hardware configurations for Diligent components. 
* Diligent Shell: It is a very lightweight process. 2 vCPUs and 4GB RAM should be sufficient.
* Diligent Minion: Depends on the concurrency and number of records in the Dataspec. About 4 vCPUs and 8GB RAM should be good to start with. If you need more concurrency from a single minion increase the CPU. On Dataspecs with larger number of rows OOM may occur. This can be addressed by increasing the amount of RAM.

# Installing and Running Diligent Minion and Shell
We plan to provide pre-build docker images for Minion and Shell. Until then we need to build from source. 

We can build the docker containers locally:
* Clone the diligent repo
* ```cd diligent```
* ```docker-compose build```

Once built we can launch the Shell and Minion containers on the respective machines. We need to ensure that ports ```9119``` and ```2112``` are exposed by the docker container for the Minion and are reachable from the other machines where Shell and Prometheus are running.

Alternatively we can build the binaries and start them locally without using Docker. We will need ```make``` and ```go``` as prerequisites.
* Clone the diligent repo
* ```make```
* On Minion machines: ```$ build/minion```
* On Shell machines: ```$ build/shell```

# Installing and Running Prometheus and Grafana
It is best to run these using docker containers. Please see the [docker compose file](https://github.com/flipkart-incubator/diligent/blob/main/docker-compose.yaml) for hints on how to do that.
* For Prometheus we need to provide the prometheus configuration file which lists the minion hosts as scrape targets
* For Grafana we need to provision the dashboard and Prometheus data source

Both of these are achieved by mounting volumes into the respective containers. You can refer to the docker-file in the repo for hints.
