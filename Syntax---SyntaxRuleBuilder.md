###Building SyntaxRules
The `SyntaxRuleBuilder` is using the `build pattern`. You just have to call several method which I will explain below to create a `SyntaxRule`.

###The Basic SyntaxRule
This is the most basic `SyntaxRule` that you can create. You always need a `fieldName` and the `dataType` of the field, otherwise you would get an `IllegalArgumentException` when you call the `SyntaxRuleBuilder#build` method.
```java
SyntaxRule syntaxRule = SyntaxRule.builder()
                            .fieldName("name")
                            .dataType(DataTypes.STRING)
                        .build();
```

###The More Advanced SyntaxRule
You can also define if the field is `unique`, `nullable` or `autoincremented`.
```java
SyntaxRule syntaxRule = SyntaxRule.builder()
                            .fieldName("id")
                            .isUnique(true)
                            .isAutoincrement(true)
                            .dataType(DataTypes.INTEGER)
                        .build();
```