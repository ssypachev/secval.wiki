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
