
```cmd
bin/kafka-console-producer.sh --topic sampletopic --bootstrap-server ghost.dev.fyre.ibm.com:9092 --command-property security.protocol=SASL_SSL  --command-property ssl.truststore.type=PEM  --command-property ssl.truststore.location=/home/kafka/kafka/ssl/kafka-cert.crt --command-property sasl.mechanism=PLAIN  --command-property 'sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="admin" password="password";'
```
```cmd
bin/kafka-console-consumer.sh --topic sampletopic --from-beginning --bootstrap-server ghost.dev.fyre.ibm.com:9092 --command-property security.protocol=SASL_SSL --command-property ssl.truststore.type=PEM --command-property ssl.truststore.location=/home/kafka/kafka/ssl/kafka-cert.crt --command-property sasl.mechanism=PLAIN --command-property 'sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="admin" password="password";'
```

