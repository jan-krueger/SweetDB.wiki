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

###3. Update
```java
if(result.isPresent()) {
    Field field = result.get().get("name").get();
    if(field.isPresent()) {
        field.update("Michael");
        table.store();
    }
}
```

