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
    Optional<Field> field = result.get().get("name");
    if(field.isPresent()) {
        field.get().update("Michael");
    }
}
```

