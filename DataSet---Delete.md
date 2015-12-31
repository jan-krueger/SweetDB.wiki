###1. Get the table
```java
Table table = database.table("users").get();
```

###2. Find the `DataSet`
```java
Optional<DataSet> result = users.findFirst(dataSet -> {

    if (dataSet.get("name").get().getValue().equals("Yonas")) {
        return true;
    }

    return false;

});
```

###3. Finally - Delete It
```java
if(result.isPresent()) {
    result.get().delete();
    table.store();
}
```

