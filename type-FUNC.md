# Functional type
`func` uses function to test argument. Function must return `true` value if matches, and `false` otherwise:
```js
let [err, options] = new Validator()
.arg("a", 2).required.ofType((a) => {
    return a % 2 == 0;
}).message("Value must be even").build();
```
Use `message(string)` method to set error message for arbitrary function.
## Usage
Functional validator can be used in three ways
1. Use function as `ofType` argument (example below)
2. Use `func` method with `operator`:
```js
new Validator()
.arg("a", 2).required.func
.operator((a) => {
    return a % 2 == 0;
}).message("Value must be even").build();
```
3. Use `ofType('func')` with operator:
```js
new Validator()
.arg("a", 2).required.ofType("func")
.operator((a) => {
    return a % 2 == 0;
}).message("Value must be even").build();
```