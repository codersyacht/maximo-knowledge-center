# Create Kafka Topic

### Author: Mohamed Jawahar Hussain

## Create Kafka Topic

**Without SSL and authentication**

```cmd
bin/kafka-topics.sh --create --if-not-exists --topic <topic-name> --bootstrap-server localhost:9092
```
**With SSL and authentication**

```cmd
bin/kafka-topics.sh --create --if-not-exists --topic <topic-name> --bootstrap-server localhost:9092 --command-config config/client.properties
```
