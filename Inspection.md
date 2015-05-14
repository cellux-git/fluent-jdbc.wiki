###Database schema inspection###
```java
DatabaseInspection databaseInspection = query.databaseInspection();
```
Returns a DatabaseInspection interface that provides access to JDBC [DatabaseMetaData](https://docs.oracle.com/javase/8/docs/api/java/sql/DatabaseMetaData.html).
####Access to JDBC DatabaseMetaData#####
Callback providing full access to DatabaseMetaData, eg:
```java
Integer dbVersion = inspection.accessMetaData(
    DatabaseMetaData::getDatabaseMajorVersion
)
```
####Iterating/mapping ResultSets returned by DatabaseMetaData####
A number of methods of DatabaseMetaData return ResultSets. For convenience, and avoid resource leaks FluentJdbc can iterate through these ResultSets and map the results as POJOs.

Eg:
```java
List<String> tableNames = inspection
    .selectFromMetaData(meta -> meta.getTables(null, null, null, null))
    .listResult(rs -> rs.getString(3));
```