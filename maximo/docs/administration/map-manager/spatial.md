# Spatial

### Author Mohamed Jawahar Hussain

## Introduction

Create a Map Manager

## Prerequisite

| Action       |  Reference    |
|--------------|---------------|
|Provide full access to the following object resources: <br> - MXMAPMAN <br> - MXAPIMAPMANAGER <br> - MXAPIMESSAGE <br> - MAXMESSAGES| [here](https://github.com/codersyacht/maximo-knowledge-center/blob/main/maximo/integration/object-structures/access.md)|

If Spatial need to run on a standalone Manage instance running on Liberty server, the following steps need to be executed.

- Open the following URL in chrome. https://basemaps.arcgis.com/
- Click in _View Site Information_.
- Select _Connection is Secure_ -> _Certificate Details_.
- Click _Details_ and _Export_.
- Save as _arcgis.com.pem_.
- Copy this file to the Liberty server's resources/security/.

```cmd
admin@ghost:~/apps/wlp/usr/servers/manage/resources/security$ pwd
/home/admin/apps/wlp/usr/servers/manage/resources/security
admin@ghost:~/apps/wlp/usr/servers/manage/resources/security$ ls
arcgis.com.pem  key.p12  ltpa.keys
admin@ghost:~/apps/wlp/usr/servers/manage/resources/security$
```
Take note of the truststore file password. If it is configured as default, the password will be available in the server's server.env.

```cmd
admin@ghost:~/apps/wlp/usr/servers/manage$ pwd
/home/admin/apps/wlp/usr/servers/manage
admin@ghost:~/apps/wlp/usr/servers/manage$ cat server.env 
keystore_password=XZmSvmB9jQXaIc83Ax228mm
ltpa_keys_password=5gRrmcLXTRyHMK5Uq1hbhqU
```
Navigate to the server's resources/security/, and execute the following command. Pass the keystore/truststore password at prompt.

```CMD
keytool -importcert -alias arcgis.com -file arcgis.com.pem -keystore key.p12 -storetype PKCS12
```

## Process Diagram

```mermaid
graph LR
A[Object Structure Access] --> B[Set Content Security Policy]
B --> C[Create Map Manager]
```

## Execution Steps

Create a new Map Manager with the following configuration.

| Property       |  Value    |
|--------------|---------------|
|Map|Spatial|
|Description|Spatial|
|Map Provider Name|Maximo Spatial|
|Length and Distance Unit|Miles|
|Optimization Cleanup|30|
|Enable map?|Enable|
|MAF map component?|Enable|
|||
