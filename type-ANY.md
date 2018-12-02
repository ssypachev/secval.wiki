# ANY
`any` type passes any value.
```js
let [err, options] = new Validator()
.arg('a', ["a", 1, {}]).required.any.build();
```
`any` is default type. If type was not mentioned, then any value would pass (except undefined for `required`):
```js
let [err, options] = new Validator()
.arg('a', ["a", 1, {}]).required.build();
		
chai.expect(options.a).to.deep.equal(["a", 1, {}]);
```