###SyntaxRule
A set of `SyntaxRules` are compareable to SQL schemas. They define the syntax and the design of a `Table` of a `SweetDB`. You can define the `fieldName`, `DataType`, if the field has to be `unique`, if the field is `autoincrementing` or/and if the field is `nullable`.

* `fieldName` 
    * _The name of the field in the table._
* `DataType`
    *  _The `DataType` (e.g.: `FLOAT`, `STRING`) of the field._
* `unique` (optional)
    *  _A unique field on a column is an index on that column that also enforces the constraint that you cannot have two equal values in that column in two different `DataSets`._
* `nullable` (optional)
    *  _The value of the field can be `null`._
* `autoincrement` (optional)
     *  _SweetDB assigns sequence numbers automatically. This rule can only be assigned to `DataTypes.INTEGER` or `DataTypes.LONG` fields._