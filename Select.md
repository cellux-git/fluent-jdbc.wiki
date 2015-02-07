####Select queries#####
All result rows of a select query will be mapped to single java object by a Mapper.
#####Mappers#####
Implemented manually
```java
Mapper<Customer> manualCustomerMapper = resultSet -> {
	return new Customer(resultSet.getString("NAME"));
}
```
Generated baed on object field name / column name matching (case-insensitive, ignoring '_')
```java
ObjectMappers objectMappers = ObjectMappers.builder().build();
...
Mapper<Customer> generatedCustomerMapper = objectMappers.forClass(Customer.class);
```