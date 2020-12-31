# General
All values between `<` `>` are expressions.
### Print
`print(<arg>)` prints the arguments string representation to the console.
### Count
`<obj>.count()` returns the `<obj>` length, can be called on an `array` or a `string`.
# Array functions:
## Editors

### Remove
`<array>.remove(<index>)`
### Insert
`<array>.insert(<index>, <item>)`
## Mutators
The arguments `<evaluation>` and `<action>` can both be either an anonymous function or a lambda expression.
Anonymous functions are the same as normal functions, except that they don't have a name, and that they can be used as an expression.
Example:
```
even = [1,2,3,4,5,6,7,8,9,10].filter(box (num) { return num % 2 == 0; } );
// [2, 4, 6, 8, 10]
```
The same example with a lambda expression:
```
even = [1,2,3,4,5,6,7,8,9,10].filter(lambda (num) => num % 2 == 0);
// [2, 4, 6, 8, 10]
```
### Filter
`<array>.filter(<evaluation>)` Returns all the items for which `<evaluation>` returns `true`.
### Mutate
`<array>.mutate(<evaluation>)` Returns the result of `<evaluation>` for each item in an `array`.
### Foreach
`<array>.foreach(<action>)` Returns `<nil>`. Executes `<action>` for each item in `<array>`