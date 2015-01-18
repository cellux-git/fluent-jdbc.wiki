Welcome to the fluent-jdbc wiki!

####About FluentJdbc####

FluentJdbc provides a fluent API for executing JDBC SQL queries in Java 8. The main focus is on querying convenience 
and easy integration with most connection pooling and transaction managing solutions.

FluentJdbc is lightweight and has no external dependencies.

#####Main advantages over plain JDBC#####
- a flexible, functional API making the most common JDBC operations trivial one-liners
- implicit resource management, avoiding leaks of Connections, PreparedStatements, ResultSets
- out of the box support for java.time, Extension API for more custom types
- support for automatic mapping of results to java beans
- named query parameters

```
<dependency>
    <groupId>org.fluentjdbc</groupId>
    <artifactId>fluentjdbc</artifactId>
    <version>0.8</version>
</dependency>
```

[Get started guide](https://github.com/zsoltherpai/fluent-jdbc/wiki/Get-started-guide)  
[Javadoc](http://zsoltherpai.github.io/fluent-jdbc/apidocs-0.8)