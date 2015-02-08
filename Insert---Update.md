###Insert and Update queries####
```java
query.update(sqlQuery)...
```
Creates an insert or update query that can be parameterized executed.
####Parameters####
Both positional and named parameters are supported
```java
UpdateResult result = query
	.update("UPDATE CUSTOMER SET NAME = ?, ADDRESS = ?")
	.params("John Doe", "Dallas")
	.run();
```
```java
Map<String, Object> namedParams = new HashMap<>();
namedParams.put("name", "John Doe");
namedParams.put("address", "Dallas");

UpdateResult result = query
	.update("UPDATE CUSTOMER SET NAME = :name, ADDRESS = :address")
	.namedParams(namedParams)
	.run();
```
####Update result####
UpdateResult contains stats about a successfully executed query. Note: errors trigger exceptions
```java
UpdateResult result = query ...
Long affectedRows = result.affectedRows();
```