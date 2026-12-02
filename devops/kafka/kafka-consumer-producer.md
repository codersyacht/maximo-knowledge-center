
```cmd
bin/kafka-console-producer.sh \
  --bootstrap-server ://ibm.com \
  --topic test-ssl \
  --producer-property security.protocol=SSL \
  --producer-property ssl.truststore.type=PEM \
  --producer-property ssl.truststore.location=/home/kafka/kafka/ssl/kafka-cert.crt
```

```cmd
bin/kafka-console-consumer.sh \
  --bootstrap-server ://ibm.com \
  --topic test-ssl \
  --from-beginning \
  --consumer-property security.protocol=SSL \
  --consumer-property ssl.truststore.type=PEM \
  --consumer-property ssl.truststore.location=/home/kafka/kafka/ssl/kafka-cert.crt
```
