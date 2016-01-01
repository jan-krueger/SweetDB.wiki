![Insert Graphic](http://i.imgur.com/GX6rpyb.png)

###1. Get the table
```java
Table table = database.table("users").get();
```

###2. Insert Data
```java
table.insert()
    .add("name", "Yonas")
    .add("active", false)
    .add("time", Timestamp.from(Instant.now()))
.build();

table.store();
```

Tada - the code above stores a new `DataSet` in the `users` table.