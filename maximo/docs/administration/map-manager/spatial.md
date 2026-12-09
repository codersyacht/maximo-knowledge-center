# Spatial

### Author Mohamed Jawahar Hussain

## Introduction

Create a Spatial Map Manager.

## Prerequisite

| Action       |  Reference    |
|--------------|---------------|
|Provide full access to the following object resources: <br> - MXMAPMAN <br> - MXAPIMAPMANAGER <br> - MXAPIMESSAGE <br> - MAXMESSAGES| [here](/maximo/docs/integration/object-structures/access.md)|

If Spatial needs to run on a standalone Manage instance running on Liberty server, the following steps need to be executed to import the arcgis certificates. If it is hosted in Openshift the certificates would be present by default.

**Importing arcgis certificate into Liberty Server.**
```
openssl s_client -showcerts -servername "$H" -connect "$H:443" </dev/null 2>/dev/null | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="arcgis_"a".pem"; print >out}'
```
Take note of the truststore file password. If it is configured as default, the password will be available in the server's server.env.

```cmd
admin@ghost:~/apps/wlp/usr/servers/manage$ pwd
/home/admin/apps/wlp/usr/servers/manage
admin@ghost:~/apps/wlp/usr/servers/manage$ cat server.env 
keystore_password=XZmSvmB9jQXaIc83Ax228mm
ltpa_keys_password=5gRrmcLXTRyHMK5Uq1hbhqU
```

```
keytool -importcert -noprompt -trustcacerts -alias arcgis_1 -file arcgis_1.pem -keystore key.p12 -storetype PKCS12 -storepass XZmSvmB9jQXaIc83Ax228mm
keytool -importcert -noprompt -trustcacerts -alias arcgis_2 -file arcgis_2.pem -keystore key.p12 -storetype PKCS12 -storepass XZmSvmB9jQXaIc83Ax228mm
keytool -importcert -noprompt -trustcacerts -alias arcgis_3 -file arcgis_3.pem -keystore key.p12 -storetype PKCS12 -storepass XZmSvmB9jQXaIc83Ax228mm
```
Check the certificates

```cmd
keytool -list -v -keystore key.p12 -storetype PKCS12 -storepass XZmSvmB9jQXaIc83Ax228mm | grep -E "Alias name:|Entry type:|Owner:|Issuer:|Valid from:"
```


## Process Diagram

```mermaid
graph LR
A[Object Structure Access] --> B[Set Content Security Policy]
B --> C[Create Map Manager]
```

## Execution Steps

Note: API to create a Spatial Map Manager is available [here](/maximo/api/administration/map-manager/create-map-manager-spatial.json). If API is used to create the configuration, ensure to manually execute the Map Services section.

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

**Sites**

| Property       |  Value    |
|--------------|---------------|
|Ste|Bedford|
|Zoom Level|15|

**Map Provider Options**

| Property       |  Value    |
|--------------|---------------|
|Geocode service URL|https://geocode.arcgis.com/arcgis/rest/services/World/GeocodeServer|
|Route service URL|https://route.arcgis.com/arcgis/rest/services/World/Route/NAServer/Route_World|

**Map Services**

| Property       |  Value    |
|--------------|---------------|
|Name|Basemap|
|Order|10|
|URL|https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer|
|Visible|Enable|

**Map Tips**

Ensure the following objects:

|Object|
|------|
|AMCREW|
|ASSET|
|LOCATIONS|
|SERVICEADDRESS|
|SR|
|WEATHERALERTIMPACT|
|WOACTIVITY|
|WORKORDER|

**Menu Items**

|Menu ITem|Dialog Identifier|Data Source relationship|
|--|--|--|
|Asset Details|astdetails|ASSET|
|Drill Down|drilldown|ASSET|
|Assign Work Order|wo_assign_resource||
|View Work Details|wopms_byasset|ASSET|

**Services**

|Property|Value|
|---|---|
|Geometry Service URL|https://sampleserver6.arcgisonline.com/arcgis/rest/services/Utilities/Geometry/GeometryServer|
|Print and Export Service|https://sampleserver6.arcgisonline.com/arcgis/rest/services/Utilities/PrintingTools/GPServer|
|Spatial Route Matrix Direct Request - Distance matrix service URL - Job Request |https://logistics.arcgis.com/arcgis/rest/services/World/OriginDestinationCostMatrix/GPServer/GenerateOriginDestinationCostMatrix|

**Application**

|Application|Description|
|--|--|
|ASSET|ASSET|
|SR|Service Request|
|WOTRACK|Work Order|

## Success Criterla

Open Map in Service Address. Plot the location and save.