# Argument validation

Import the library

`const { Validator } = require('secval');`

Create instance of validator, add source and all variables. Simple example
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("int").build();
```
Here, `Validator` is instance of secval validator. Method `with` adds source where validator will seek for arguments,
`arg` adds new argument, `build` returns err and processed data.
This example also can be rewriten like this:
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.int.build();
```
Here `int` is alias for `ofType('int')`. Also, `with` is not required:
```js
let somedata = 100500;
let [err, options] = new Validator()
.arg("a", somedata).required.ofType("int").build();
```

## Supported types
At the moment secval supports

- string (typename `string`)
- int (typename `int`)
- boolean (typename `bool`)
- float (typename `float`)
- object (typename `object`)
- array (typename `array`)
- regexp (typename `regular`)
- enumeration of string (typename `enumeration`)
- functional testing (typename `func`)

Each type can be added with chain method `ofType(<type name>)`, or directly with alias. Each type has different modifiers, that change it behaviour.
## float
Float validator. Casts to number.
```js
let arg = {
    a: 12.34
};
let [err, options] = new Validator().with(arg)
.arg("a").required.float.build();
```
## modifiers
### min
`min(number)`
### max
`max(number)`
### between
`between(number, number)`

## string
Validates **any** value as string (if not `strict`)
## modifiers
### min
`min(number)` - min length of string
`max(number)` - max length of string
`between(number. number)` - min and max length
`trim` - to trim value before validation
`strict` - if set, then argument must be of type string, otherwise **any** value would be cast to string


