###1. Get the table and find data
Please take a look at this to learn how to find your data: [Find DataSet](https://github.com/sweetcode/SweetDB/wiki/DataSet---Find)

###2. Update
```java
if(result.isPresent()) {
    Optional<Field> field = result.get().get("name");
    if(field.isPresent()) {
        field.get().update("Michael");
    }
}
```

