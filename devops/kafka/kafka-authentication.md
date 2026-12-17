# Kafka Authentication

### Author: Mohamed Jawahar Hussain

## Enabling Kafka Authentication

```prop
sasl.enabled.mechanisms=PLAIN 
sasl.mechanism.inter.broker.protocol=PLAIN
listener.name.sasl_ssl.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="kafka" password="LabMachine4Training!" user_admin="LabMachine4Training!";
```
