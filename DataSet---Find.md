###Find data in your tables

###First of all: Get the table
```java
Table table = database.table("users").get();
```

###All
The code below finds all `DataSets` where the field `name` has the value `Yonas`.
```java
List<DataSet> result = table.find(dataSet -> {

    if(dataSet.get("name").get().getValue().equals("Yonas")) {
        return true;
    }

    return false;

});
```

##First
The code below only returns the first result of the search.
```java
Optional<DataSet> result = users.findFirst(dataSet -> {

    if (dataSet.get("name").get().getValue().equals("Yonas")) {
        return true;
    }

    return false;

});
```

###Any
The code below just takes the first element that it's find. This is sometimes faster than the `Table#findFirst` method because it doesn't take care about the position of the element.
```java
Optional<DataSet> result = users.findAny(dataSet -> {

    if (dataSet.get("name").get().getValue().equals("Yonas")) {
        return true;
    }

    return false;

});
```

