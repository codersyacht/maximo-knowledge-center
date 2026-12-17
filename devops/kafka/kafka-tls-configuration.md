# Kafka TLS Configuration

### Author: Mohamed Jawahar Hussain

## Create Certificate

```cmd
mkdir -p /home/kafka/apps/kafka/ssl
```
```cmd
cd /home/kafka/apps/kafka/ssl
```

```cmd
sudo openssl req -newkey rsa:2048 -new -x509 -days 3650 -nodes -subj '/C=IN/ST=KA/L=BL/O=Personal/OU=Personal/emailAddress=md.jawahar@ibm.com/CN=ghost.dev.fyre.ibm.com' -addext 'subjectAltName=DNS:ghost.dev.fyre.ibm.com,DNS:localhost,IP:127.0.0.1' -out /home/kafka/kafka/ssl/kafka-cert.crt -keyout /home/kafka/kafka/ssl/kafka-cert.key
```
```cmd
sudo sh -c 'cat /home/kafka/kafka/ssl/kafka-cert.key /home/kafka/kafka/ssl/kafka-cert.crt > /home/kafka/kafka/ssl/kafka-keystore.pem'
```
```cmd
sudo chmod 600 /home/kafka/kafka/ssl/kafka-cert.key /home/kafka/kafka/ssl/kafka-keystore.pem
```
```cmd
sudo chown -R kafka:kafka /home/kafka/kafka/ssl
chmod 700 /home/kafka/kafka/ssl
chmod 600 /home/kafka/kafka/ssl/*
```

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
