# Kafka Installation

### Author: Mohamed Jawahar Hussain

## Downloading Kafka Binaries

curl -o kafka_2.13-4.3.0.tgz https://archive.apache.org/dist/kafka/4.3.0/kafka_2.13-4.3.0.tgz

tar -xvf kafka_2.13-4.3.0.tgz

mv kafka_2.13-4.3.0 kafka

rm kafka_2.13-4.3.0.tgz

## Generating Kafka Cluster ID

KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties

## Start Server

nohup bin/kafka-server-start.sh config/server.properties > ~/server.log 2>&1 &

## Stop Server

bin/kafka-server-stop.sh
