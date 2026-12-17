## Create SSL/TLS Certificate

### Prerequisite

- Type hostname command and use the hostname in all the instruction marked as &lt;host&gt;.
  
```CMD
hostname
```

**Make PEM containig a public key certificate and its associated private key**

Navigate to the folder where the certificate is to be created.

Replace the hostname ghost.dev.fyre.ibm.com with the right hostname. 
Replace _md.jawahar@ibm.com_ with a valid email id.
Replace <certificaate-name> and <private-key> with an appropriate name.

```cmd
sudo openssl req -newkey rsa:2048 -new -x509 -days 3650 -nodes -subj '/C=IN/ST=KA/L=BL/O=Personal/OU=Personal/emailAddress=md.jawahar@ibm.com/CN=ghost.dev.fyre.ibm.com' -addext 'subjectAltName=DNS:ghost.dev.fyre.ibm.com,DNS:localhost,IP:127.0.0.1' -out <certificaate-name>.crt -keyout <private-key>.key
```

Merge both the key file and certificate into a single PEM file.

```CMD
sudo cat <private-key>.key <certificaate-name>.crt > mongodb.pem
```

**Create Truststore and and certificate for accessibility from Java code**
```CMD
keytool -import -trustcacerts -keystore <truststore-name>.jks -storepass password -noprompt -file <certificate>.crt -alias <alias-name>
```
Check if certificate is added.
```cmd
keytool -list -v -keystore kafka.jks -storepass password
```

### Change Owner

```CMD
sudo chmod 777 ./*
```
```CMD
sudo chown <user>:<user> ./*
```
