###How to drop a table.
```java
Table table = database.table("users");

if(table.isPresent()) {
     table.drop();
}
```

The code drops the table `users` if it exists.