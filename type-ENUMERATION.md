# Enum type
Type `enumeration` expects argument to be string from predefined set of strings:
```js
const some = "one";
let [err, options] = new Validator()
.arg("a", some).required.enumeration("one", "two", "three").build();
```
Enumeration supports three types of arguments
1. Rest arguments
```js
new Validator().arg("a", "one").required.enumeration("one", "two", "three").build();
```
2. Array
```js
new Validator().arg("a", "two").required.enumeration(["one", "two", "three"]).build();
```
3. Object. Validator uses all keys of object as enumeration
```js
new Validator().arg("a", "one").required
    .enumeration({"one": true, "two": true, "three": true}).build();
```
## Usage
There are two possible ways to define enum validator. First one can use method `enumeration(...args)` (aka `enumeration(Array)` or `enumeration(Object)`). Second is `ofType` method with `operator` method. But `operator` _expects Object as argument_:
```js
new Validator().arg("a", "one").required.ofType("enum")
    .operator({"one": true, "two": true, "three": true}).build();
```