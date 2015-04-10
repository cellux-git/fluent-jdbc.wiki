This guide shows how to get started with FluentJdbc in a project.
###Requirements###
Java 8
###Include FluentJdbc library###
```xml
<dependency>
    <groupId>org.codejargon</groupId>
    <artifactId>fluentjdbc</artifactId>
    <version>0.9.3</version>
</dependency>
```
###Set up FluentJdbc instance###
A FluentJdbc instance is responsible for configuring FluentJdbc for a project and provides access to the Query API. The Query API needs access to JDBC Connections, provided by a ConnectionProvider. The following example shows this based on a JDBC DataSource.
```java
DataSource dataSource = ...
ConnectionProvider provider = new DataSourceConnectionProvider(dataSource);
FluentJdbc fluentJdbc = new FluentJdbcBuilder()
	.connectionProvider(provider)
        // optional other configuration
	.build();
```
Note: There are many other ways than using a DataSource to integrate FluentJdbc to an environment. See further details at the Integration / ConnectionProvider section in the sidebar. 
####Create a Query API instance####
With the configured ConnectionProvider
```java
Query query = fluentJdbc.query();
```
Alternatively with a given Connection instance
```java
Connection connection = ...
Query query = fluentJdbc.queryOn(connection);
```
The Query interface can then be used to execute SQL queries.
###Querying###
Some examples:
####Update or insert queries####
Check [Insert / Update](https://github.com/zsoltherpai/fluent-jdbc/wiki/Insert---Update) page for detailed usage instructions. Some examples:

With positional parameters
```java
UpdateResult result = query
	.update("UPDATE CUSTOMER SET NAME = ?, ADDRESS = ?")
	.params("John Doe", "Dallas")
	.run();
```
With named parameters
```java
Map<String, Object> namedParams = new HashMap<>();
namedParams.put("name", "John Doe");
namedParams.put("address", "Dallas");

UpdateResult result = query
	.update("UPDATE CUSTOMER SET NAME = :name, ADDRESS = :address")
	.namedParams(namedParams)
	.run();
```
####Select queries#####
Check the [Select]([Select](https://github.com/zsoltherpai/fluent-jdbc/wiki/Select)) page for detailed usage details on select querying and result mapping. Some examples:
#####List of results#####
```java
List<Customer> customer = query
	.select("SELECT * FROM CUSTOMER WHERE NAME = ?")
	.params("John Doe")
	.listResult(resultSet -> new Customer(resultSet.getString("NAME")));
```
#####First result#####
```java
Optional<Customer> firstCustomer = query
	.select("SELECT * FROM CUSTOMER WHERE NAME = ?")
	.params("John Doe")
	.firstResult(customerMapper);
```
#####Single result, convenience mappers#####
```java
Map<String, Object> namedParams = ...
Long count = query
	.select("SELECT COUNT(*) FROM CUSTOMER WHERE NAME = :name")
	.namedParams(namedParams)
	.singleResult(Mappers.singleLong());
```
#####Iterating large resultsets#####
```java
query
    .select("SELECT * FROM CUSTOMER")
    .iterateResult(customerMapper, (customer) -> {
        // do something with the customer
    });
```
####Batch inserts or updates####
Check [Batch](https://github.com/zsoltherpai/fluent-jdbc/wiki/Batch) page for more usage details. Some examples:

With positional parameters:
```java
Iterator<List<Object>> params = ...;
query
	.batch("INSERT INTO CUSTOMER(NAME, ADDRESS) VALUES(?, ?)")
	.params(params)
	.run();
```
With named parameters:
```java
Iterator<Map<String, Object>> params = ...;
query
	.batch("INSERT INTO CUSTOMER(NAME, ADDRESS) VALUES(:name, :address)")
	.namedParams(params)
	.run();
```
####Custom parameter types####
Parameters can be normal JDBC types (Integer, Long, String, BigDecimal, java.sql.Date, ...) or java.time types - supported out of the box.
```java
query
	.update("UPDATE CUSTOMER SET DEADLINE = ?, UPDATED = ?")
	.params(LocalDate.of(2015, Month.MARCH, 5), Instant.now())
	.run();
```

Support for more types can be configured. See [Query parameter types](https://github.com/zsoltherpai/fluent-jdbc/wiki/Query-parameter-types) page for more details

####Transactions####
Queries through the Query API are executed in transactions if the connections provided (either directly
or by the ConnectionProvider implementation) are transaction managed. See [Transactions](https://github.com/zsoltherpai/fluent-jdbc/wiki/Transactions) section in the documentation for more details and examples.

