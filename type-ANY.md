# ANY
`any` type passes any value.
```js
let [err, options] = new Validator()
.arg('a', ["a", 1, {}]).required.any.build();
```