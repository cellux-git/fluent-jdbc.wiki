JEE EJB containers provide transaction-aware DataSources. It is the simplest way to integrate with FluentJdbc.
```java
@Resource
DataSource dataSource;
...
void createConnectionProvider() {
    ConnectionProvider cp = new DataSourceConnectionProvider(dataSource);
}
```