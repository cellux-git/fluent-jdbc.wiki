FluentJdbc can be configured / customized through it's builder:
```java
FluentJdbc fluentJdbc = new FluentJdbcBuilder()
    // configuration
    .build();
```
###### connectionProvider(cp) ######
Sets a ConnectionProvider for FluentJdbc to provide the Query API with Connections. See [ConnectionProvider](https://github.com/zsoltherpai/fluent-jdbc/wiki/ConnectionProvider) page for details and possible implementations.

###### paramSetters(setters) ######
Adds parameter setters to support query parameters of custom types, like UUID or other value objects. java.time is supported by default. Setters can be defined to override existing types - if necessary. Refer to Query parameter types for setter implementation details.

###### defaultFetchSize(Integer rows) ######
Overrides vendor default fetch size for select queries. Some vendors may have fetch sizes that results in bad performance (Oracle has 10), or memory issues (MySQL fetch size is infinite). 