[go back to: Database-Connection](https://github.com/derElias/udvide-Server/wiki/Database-Connection)

# Summary
`access_DB`  
This class offers fallback mechanisms for classes managing an open connection to a sql database

|public static methods|
|---|
|[prepareExecuteFetchStatement(string $preparesql, $executesql = null)](#prepareexecutefetchstatement)|
|[prepareStatement(string $preparesql)](#preparestatement)|
|[executeFetchStatement($executesql = null)](#executefetchstatement)|
|[prepareExecuteStatementGetAffected(string $preparesql, $executesql = null)](#prepareexecutestatementgetaffected)|


# Public Static Methods

### prepareExecuteFetchStatement
`prepareExecuteFetchStatement(string $preparesql, $executesql = null)`  
creates Prepared Statement and fetches the result rows associativly.

|Parameters||
|---|---|
|preparesql|(prepared) SQL-Statement|
|executesql|Array of inserted/unsave values|

|Returns||
|---|---|
|Array|Array of associative arrays representing the rows|
|false|result is empty|


### prepareStatement
`prepareStatement(string $preparesql)`
Prepares Statement

|Parameters||
|---|---|
|preparesql|(prepared) SQL-Statement|

|Returns||
|---|---|
|true|indicates success|

### executeFetchStatement
`executeFetchStatement($executesql = null)`
sends the request and fetches the result rows associativly.

|Parameters||
|---|---|
|executesql|Array of inserted/unsave values|

|Returns||
|---|---|
|Array|Array of associative arrays representing the rows|
|false|result is empty|

### prepareExecuteStatementGetAffected
creates Prepared Statement and fetches the affected row identifiers.

|Parameters||
|---|---|
|preparesql|(prepared) SQL-Statement|
|executesql|Array of inserted/unsave values|

|Returns||
|---|---|
|Array|Array of affected row identifiers|
|false|result is empty|

[<div align="right">go on to: Class-dbaccessPDOUdv](https://github.com/derElias/udvide-Server/wiki/Class-dbaccessPDOUdv)