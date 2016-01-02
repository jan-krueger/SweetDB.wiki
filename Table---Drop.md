###How to drop a table.
```java
Optional<Table> table = database.table("users");

if(table.isPresent()) {
     table.get().drop();
}
```

The code drops the table `users` if it exists.