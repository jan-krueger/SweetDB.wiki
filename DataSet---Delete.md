###1. Get the table and find data
Please take a look at this to learn how to find your data: [Find DataSet](https://github.com/sweetcode/SweetDB/wiki/DataSet---Find)

###2. Finally - Delete It
```java
if(result.isPresent()) {
    result.get().delete();
    table.store();
}
```

