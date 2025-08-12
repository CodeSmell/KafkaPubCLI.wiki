# Welcome to the Kafka CLI Publishing Utility

This repo contains a simple command line utility written in Java. It is designed to run continuously monitoring a directory and publishing the contents of each file to a Kafka topic. It was primarily designed with the intention of making it easy for developers to push files to Kafka while testing a consumer application.

# Running Apache Kafka using containers
These instructions will provide the basic steps to running [Kafka](https://kafka.apache.org) using [Podman](https://podman.io). It will be assumed that Podman Desktop, Podman and Podman Compose are setup and installed. 

## Running everything
Start the podman engine

```shell
podman machine start
```

## The Compose file(s)

### Single Broker
A docker compose file was created to manage zookeeper and a single Kafka broker. The file `kafka-compose.yml` is stored under `src/main/kafka` 

This can be started as follows:
```shell
podman compose --file kafka-compose.yml up -d

[+] Running 3/3
 ✔ Network kafka_default  Created                                                                                                                   
 ✔ Container zookeeper1   Started                                                                                                             
 ✔ Container broker1      Started
```

Note: On macOS the Podman Compose via Podman Desktop will delegate to the standard Docker Compose binary for compatibility.  

### Small Cluster
A docker compose file was created using GitHub Copilot chat. The intent was to run a Kafka cluster locally for testing Kafka applications. It starts zookeeper and a cluster with 3 brokers. The file `kafka-cluster-compose.yml` is stored under `src/main/kafka` 

Note: after trying to use `cp-kafka:latest` there were several issues including using KRaft over Zookeeper and setting up `KAFKA_PROCESS_ROLES` and `CLUSTER_ID`. After working through that in Copilot chat it recommended using `cp-kafka:7.5.3`. Overall there were several issues with the compose file that was proposed by Copilot. It made several efforts to debug the issues in an iterative fashion. Eventually I ended up abandoning the version offered by Copilot and moved to working with something based on [the docker-compose.yml in the Confluent repo](https://github.com/confluentinc/cp-all-in-one/blob/7.5.3-post/cp-all-in-one/docker-compose.yml)

Note: After playing with a new compose file, it was verified with ChatGPT to see what it would recommend. 
It suggested setting `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` and `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` to 3. 
It also fixed the `KAFKA_LISTENERS` and `KAFKA_ADVERTISED_LISTENERS` setup that Copilot had trouble with. 

This can be started as follows:
```shell
podman compose --file kafka-cluster-compose.yml up -d

[+] Running 5/5
 ✔ Container zookeeper  Started                                                                                                                
 ✔ Container kafka1     Started                                                                                                                     
 ✔ Container kafka2     Started                                                                                                                     
 ✔ Container kafka3     Started                                                                                                                     
```

### Checking the containers
The easiest way to verify the containers are running is via Podman Desktop. But they can also be checked via the command line

```shell
podman ps -a
```
They should all report a status of Up

Accessing the logs

```shell
podman logs kafka1
```

### Stopping the containers and data persistence
The containers can be stopped via Podman Desktop. 
They can also be stopped via the command line

Using `stop` will allow the data written to the topics to survive restarts

```shell
podman compose --file kafka-compose.yml stop
```

Then use 
```shell
podman compose --file kafka-compose.yml start
```

If using `down` the data will not survive the restart

```shell
podman compose --file kafka-compose.yml down
```
Then use 
```shell
podman compose --file kafka-compose.yml up -d
```

## Running Kafka CLI 

We can install the Apache Kafka CLI tools locally. This is the easiest way to run various commands against the broker(s).

```shell
    brew install kafka
```

These don't have to be installed locally, we can also run Kafka commands on one of the brokers.
That can be done via an interactive bash shell

```shell
podman exec -it kafka1 bash
```


### Listing the topics

```shell
kafka-topics --list --bootstrap-server localhost:9092
```

### Creating a topic

This will create the topic `foo` with 3 partitions 

``` shell
kafka-topics --create \
 --bootstrap-server localhost:9092 \
 --partitions 3 --replication-factor 1 \
 --topic foo
```

Note: if using the cluster we can set the replication factor to 3

### Publishing a message to the topic
The utility in this repo will be used to publish messages. The Kafka CLI tool is just being used to verify everything is working

``` shell
kafka-console-producer --bootstrap-server localhost:9092 \
 --topic foo
```

### Consuming messages from the topic
The utility in this repo was built with the intention of testing other Kafka consuming applications. The Kafka CLI tool is being used to verify everything is working. It can also be used to test this utility. 

``` shell
kafka-console-consumer --bootstrap-server localhost:9092 \
  --property print.key=true \
  --property print.partition=true \
  --property print.headers=true \
  --topic foo \
  --from-beginning
```