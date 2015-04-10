#### Instantiating #####
A Query interface can be created based on Connections from the ConnectionProvider:
```java
Query query = fluentJdbc.query();
```
Or based on a specific Connection instance (eg for one session use):
```java
Connection connection = ...
Query query = fluentJdbc.queryOn(connection);
```
#### Using the Query interface ####
Query instance is thread-safe (given it's [ConnectionProvider](https://github.com/zsoltherpai/fluent-jdbc/wiki/ConnectionProvider) is thread-safe), can be used to run any number of queries. An application - in general - instantiates a single instance of Query to use it for all of it's FluentJdbc query operations.

Supported operations are:
* [Select](https://github.com/zsoltherpai/fluent-jdbc/wiki/Select)
* [Insert / update](https://github.com/zsoltherpai/fluent-jdbc/wiki/Insert---Update)
* [Batch insert / update](https://github.com/zsoltherpai/fluent-jdbc/wiki/Batch)

#### Comments ####
All methods return non-null objects and immutable collections.