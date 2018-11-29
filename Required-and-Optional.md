# Required
`required` parameters can not have default value:
```js
const [err, options] = new Validator().with(req.params)
.arg('ouid').required.string.build();
```
`optional` parameters can have default value. Default value will be validated too. If optional parameter doesn't have default value then it would be omited.
```js
let arg = {};
let [err, options] = new Validator()
.with(arg).arg('a').optional.int.build();
```
In this example `options` equals to `{}`.

```js
[err, options] = new Validator()
.with(arg).arg('a').optional.default(35).int.build();
```
In this example `options` equals `{ a: 35 }`

This example fails with err:
```js
[err, options] = new Validator()
.with(arg).arg('a').optional.default('beef').int.build();
```