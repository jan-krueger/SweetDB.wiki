##`SweetDB#autosave`
When this modus is activated (`true`) the database will store the affected data every time when something is changing (`update`, `insert`, `delete`). Default: `false`.
```java
database.autosave(true / false);
```

##`SweetDB#debugging`
When this modus is activated (`true`) then the API will throw `Exceptions` with more information about the error that occurred instead of just returning `false`. Default: `false`.
```java
database.debugging(true / false);
```


##`SweetDB#storageThreads`
The number of threads that are available for **each** `Table` to store data on the disk. Default: `10`.
```java
database.storageThreads(10);
```