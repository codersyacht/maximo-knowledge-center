# Kafka Installation

### Author: Mohamed Jawahar Hussain

## Downloading Kafka Binaries

```cmd
curl -o kafka_2.13-4.3.0.tgz https://archive.apache.org/dist/kafka/4.3.0/kafka_2.13-4.3.0.tgz
```
```cmd
tar -xvf kafka_2.13-4.3.0.tgz
```
```cmd
mv kafka_2.13-4.3.0 kafka
```
```cmd
rm kafka_2.13-4.3.0.tgz
```

## Generating Kafka Cluster ID

```
cd /home/kafka/apps/kafka
```
```cmd
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
```
```cmd
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
```

## Start Server

```cmd
nohup bin/kafka-server-start.sh config/server.properties > ./server.log 2>&1 &
```

## Stop Server

```cmd
bin/kafka-server-stop.sh
```
