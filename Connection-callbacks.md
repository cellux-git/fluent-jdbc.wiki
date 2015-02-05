A ConnectionProvider can be implemented to fetch Connection objects from Connection callbacks. Such mechanism is relatively often used in frameworks to provide access to managed Connections. The following example uses Spring's JdbcTemplate as an example:
```java
JdbcTemplate jdbcTemplate = ...
ConnectionProvider provider = query -> {
    jdbcTemplate.execute(connection -> {
        query.receive(connection);
    });
}
```