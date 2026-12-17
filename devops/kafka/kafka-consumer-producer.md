
```cmd
bin/kafka-console-producer.sh --topic sampletopic --bootstrap-server ghost.dev.fyre.ibm.com:9092 --command-config config/client.properties
```
```cmd
bin/kafka-console-consumer.sh --topic sampletopic --from-beginning --bootstrap-server ghost.dev.fyre.ibm.com:9092 --command-config config/client.properties
```

