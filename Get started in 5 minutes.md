####Include FluentJdbc to your project####
```
<dependency>
    <groupId>org.fluentjdbc</groupId>
    <artifactId>fluentjdbc</artifactId>
    <version>0.8</version>
</dependency>
```
note: it won't bring any additional transitive dependencies.

####Create a FluentJdbc instance####
The recommended way to integrate FluentJdbc to your environment is to add a ConnectionProvider. Note that setting a ConnectionProvider is not mandatory, JDBC Connection objects can be directly passed to the API.

######Providing connections from a JDBC DataSource######
```java
DataSource dataSource = ...
FluentJdbc fluentJdbc = new FluentJdbcBuilder()
  .connectionProvider(new DataSourceConnectionProvider(dataSource))
  .build();
```
######Providing connections from a callback mechanism######
Connections can be also acquired from a Connection callback
The following example demonstrates this with spring's jdbc template
```java
JdbcTemplate jdbcTemplate = ...
ConnectionProvider provider = query -> {
    jdbcTemplate.execute(connection -> {
        query.receive(connection);
    });
}
```
####Querying ####






Note: other implementations of ConnectionProvider can be used to provide connections in other ways - eg through a Connection callback mechanism.
ConnectionProvider 

