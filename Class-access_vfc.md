[Go back to: Test Cases](https://github.com/derElias/udvide-Server/wiki/Test-Cases)

# Summary
Represents a Request to send to vuforia web service. It builds from the values set a valid request according to the guidelines described at [their Documentation](https://library.vuforia.com/articles/Solution/How-To-Use-the-Vuforia-Web-Services-API)

|Constants||
|---|---|
|[url](#url)|see VWS docu|
|[targetRequestPath](#targetrequestpath)|see VWS docu|
|[targetSummaryPath](#targetsummarypath)|see VWS docu|

|Private Fields||
|---|---|
|accessMethod|defines the action to execute as string from "create","get","getAll","update","delete","summarize","summarizeAll"|
|targetId|the VWS-unique target identifier (length == 32)|
|targetName|the database-unique target identifier (cannot be empty or longer that 64 chars)|
|image|contains the JPG image marker in clear text (max 2mb)|
|meta|contains the metadatapackage in clear text (max 2mb)|
|activeflag|enables or disables target recognition for specific target (bool|null)|
|access_key|grants access to the vf Database; stored in git-excluded keys.json|
|secret_key|grants access to the vf Database; stored in git-excluded keys.json|

|Public Methods|
|---|
|[__construct()](#construct)|
|[setters](#setters)|
|[execute()](#execute)|

|Private Methods|
|---|
|[calls](#calls)|
|[buildTmsSignature(HTTP_Request2 $request , string $secret_key)](#buildtmssignature)|
|[setCommonValuesAndSend(HTTP_Request2 $request)](#setcommonvaluesandsend)|

# Constants
### url
`url = "https://vws.vuforia.com"`
Defined by VWS-API docu

### targetRequestPath 
`targetRequestPath = "/targets"`
Defined by VWS-API docu

### targetSummaryPath 
`targetSummaryPath = "/summary"`
Defined by VWS-API docu

# Public Methods
### construct
`__construct()`
initializes access/secret keys from keys.json

### setters
fluent setters enforcing (most) of the restrictions mentioned @ "private Fields" above

|Parameters||
|---|---|
|null|ignores set|
|mixed|value to be set|

|Return Value||
|---|---|
|access_vfc|the modified object ($this)|

### execute
`execute()`
Executes a "$accessMethod" query to the VWS-API

|Return Value||
|---|---|
|HTTP_Request2/HTTP_Response2|contains the answer from VWS|

# Private Methods
### calls
Build a HTTP_Request2 object initializes it based on the respective function and the VWS docu

|Return Value||
|---|---|
|HTTP_Request2/HTTP_Response2|contains the answer from VWS|

### buildTmsSignature
`buildTmsSignature(HTTP_Request2 $request , string $secret_key )`
this method generates the required authentification signature for VWS

|Return Value||
|---|---|
|string|authentification|

### setCommonValuesAndSend
`setCommonValuesAndSend(HTTP_Request2 $request)`
supports calls by setting the common headers and sending

|Return Value||
|---|---|
|HTTP_Request2/HTTP_Response2|contains the answer from VWS|

[<div align="right">go on to: Database Connection](https://github.com/derElias/udvide-Server/wiki/Database-Connection)