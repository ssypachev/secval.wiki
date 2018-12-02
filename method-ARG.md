# ARG
`arg(string)` - validates argument within source, defined with `with`:
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("int").min(3).build();
```
`arg(name: string, value: any)` - validates argument and gives it name:
```js
let valueToValidate = "one";
let [err, options] = new Validator()
.arg("a", valueToValidate).required.enumeration("one", "two", "three").build();
/*
options === { a: "one" }
*/
```
`arg` defult type is `any`.