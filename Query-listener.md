Query listener - if configured - will be called after each SQL query (whether successful or not). This may be used for logging, performance monitoring, error recovery. A simple example that logs all successfully executed SQL queries along with their execution time:
```java
AfterQueryListener listener = executionDetails -> {
    if(executionDetails.success()) {
        log.debug(
            String.format(
                "Query %s took %s seconds to execute", 
                executionDetails.sql(), 
                executionDetails.executionTimeMs()
            )
        )
    }
};

FluentJdbc fluentJdbc = new FluentJdbcBuilder()
    // other configuration
    .afterQueryListener(listener)
    .build();

// run any queries
```
Note: Check out the [Javadoc](https://github.com/zsoltherpai/fluent-jdbc/wiki/Javadoc) for more details on AfterQueryListener.