# Kafka TLS Configuration

### Author: Mohamed Jawahar Hussain

## Create Certificate

Follow the instruction [here](/devops/system/ssl-setup.md) to create the following files under _/home/kafka/apps/kafka/ssl_ :

|File|Name|
|----|----|
|Private key|kafka.key|
|Certificate|kafka.crt|
|PEM|kafka.pem|
|Truststore|kafka.jks|

## Configure server.properties

```cmd
cd /home/kafka/apps/kafka/config
```

```prop
listeners=SASL_SSL://:9092,CONTROLLER://:9093
inter.broker.listener.name=SASL_SSL
advertised.listeners=SASL_SSL://ghost.dev.fyre.ibm.com:9092,CONTROLLER://localhost:9093
```

```prop
ssl.keystore.type=PEM
ssl.keystore.location=/home/kafka/apps/kafka/ssl/kafka.pem
ssl.truststore.type=PEM
ssl.truststore.location=/home/kafka/apps/kafka/ssl/kafka.crt
ssl.enabled.protocols=TLSv1.2
ssl.protocol=TLSv1.2
```
## Configure client.properties

```cmd
vi /home/kafka/apps/kafka/config/client.properties
```

Add the following content and save.

```prop
security.protocol=SASL_SSL
sasl.mechanism=PLAIN
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="admin" password="LabMachine4Training!";
ssl.truststore.location=/home/kafka/apps/kafka/ssl/kafka.jks
ssl.truststore.password=password
ssl.truststore.type=JKS
```
