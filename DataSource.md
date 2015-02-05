FluentJdbc includes a ConnectionProvider implementation for DataSources out of the box: 
```java
DataSource dataSource = ...
ConnectionProvider cp = new DataSourceConnectionProvider(dataSource);
```