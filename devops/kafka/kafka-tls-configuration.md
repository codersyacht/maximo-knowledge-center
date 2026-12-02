# Kafka TLS Configuration

### Author: Mohamed Jawahar Hussain

## Create Certificate

```cmd
sudo openssl req -newkey rsa:2048 -new -x509 -days 3650 -nodes -subj '/C=IN/ST=KA/L=BL/O=Personal/OU=Personal/emailAddress=md.jawahar@ibm.com/CN=ghost.dev.fyre.ibm.com' -addext 'subjectAltName=DNS:ghost.dev.fyre.ibm.com,DNS:localhost,IP:127.0.0.1' -out /home/kafka/kafka/ssl/kafka-cert.crt -keyout /home/kafka/kafka/ssl/kafka-cert.key
```
```cmd
openssl pkcs12 -export -in /home/kafka/kafka/ssl/kafka-cert.crt -inkey /home/kafka/kafka/ssl/kafka-cert.key -out /home/kafka/kafka/ssl/kafka.keystore.p12 -name kafka -passout pass:password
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
