# Kafka TLS Configuration

### Author: Mohamed Jawahar Hussain

## Create Certificate

Follow the instruction [here](maximo-knowledge-center/blob/main/devops/system/ssl-setup.md) to create the following files under _/home/kafka/apps/kafka/ssl_ :

|File|Name|
|----|----|
|Private key|kafka.key|
|Certificate|kafka.crt|
|PEM|kafka.pem|
|Truststore|kafka.jks|

## Configure server.properties

```prop
listeners=SASL_SSL://:9092,CONTROLLER://:9093
advertised.listeners=SASL_SSL://ghost.dev.fyre.ibm.com:9092,CONTROLLER://localhost:9093
inter.broker.listener.name=SASL_SSL
```

```prop
ssl.keystore.location=/home/kafka/kafka/ssl/kafka.server.keystore.jks
ssl.keystore.password=password
ssl.key.password=password
ssl.truststore.location=/home/kafka/kafka/ssl/kafka.truststore.jks
ssl.truststore.password=password
ssl.enabled.protocols=TLSv1.2ssl.protocol=TLSv1.2
```

```prop
ssl.keystore.type=PEM
ssl.keystore.location=/home/kafka/kafka/ssl/kafka-keystore.pem
ssl.truststore.type=PEM
ssl.truststore.location=/home/kafka/kafka/ssl/kafka-cert.crt
ssl.enabled.protocols=TLSv1.2
ssl.protocol=TLSv1.2
```
