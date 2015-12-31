In this part of the wiki I will show you how to create a table.

```java
sweetDB.createTable()
    .name("users")
    .overrideExisting(false)
        .add(
            SyntaxRuleBuilder.create()
                    .fieldName("id")
                    .isUnique(true)
                    .isAutoincrement(true)
                    .dataType(DataTypes.INTEGER)
                .build()
            )
            .add(
                SyntaxRuleBuilder.create()
                    .fieldName("name")
                    .isNullable(true)
                    .dataType(DataTypes.STRING)
                .build()
            )
            .add(
                SyntaxRuleBuilder.create()
                    .fieldName("active")
                    .dataType(DataTypes.BOOLEAN)
                .build()
            )
            .add(
                SyntaxRuleBuilder.create()
                    .fieldName("time")
                    .dataType(DataTypes.TIMESTAMP)
                .build()
            )
.build();
```

The code above creates a new table named `users` with these `fields` (or columns):
* `id`
   * The value is `unique` -> no other entry with the **same** value in this field can exist.
   * The value is auto-incremented -> This option can only be assigned to `DataTypes.INTEGER` or `DataTypes.LONG` fields. This means that you don't need to provide a number for this field, the database will automatically find the right value for it.
* `name`
   * The field is `nullable` -> you can set the value to `null` if you want to.
* `active`
* `time`

And now just store it.
```java
database.table("users").get().store();
```

You successfully created a table.