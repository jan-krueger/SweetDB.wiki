In this tutorial I will show you how to create a basic instance of SweetDB.

#The Basic Concept
SweetDB is a flat-file database - this means that it stores all data in normal files (with a `.sweet` file-extension). So you need the path to a folder where you want to store these files. This will be the first argument of the constructor.

The code below uses the folder `C:\Database` as the main directory of the database; `users` and `posts` are the tables we're looking for.
```java
SweetDB database = new SweetDB("C:\Database", "users", "posts");
```

With another constructor, you can activate the `autosave modus`. The `autossave modus` just writes everytime when you change the data of the database in the file, but be carefully because this modus can be slightly slow.
```java
SweetDB database = new SweetDB("C:\Database", true, "users", "posts");
``` 

#Load all tables
Now just call the `SweetDB#load` method to load all tables.
```java
database.load();
```

That's it. - Enjoy.
