# Object
`objects` or `ofType('object')` expects that argument is object and make another, nested validator for object. Use `end` method to hoist.
```js
let arg = {
    a: {
        b: {
            x: "123"
        },
        d: "12"
    },
    c: "lol"
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.object
    .arg("b").required.object
        .arg("x").required.int
        .end
    .arg("d").required.int
    .end
.arg("c").required.string
.build();

console.log(options);
```
Note that if `build` was called inside nested object then validator will auto-hoist, hence this example
```js
let arg = {
	a: {
		b: {
			x: "123"
		}
	}
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.object
	.arg("b").required.object
		.arg("x").required.int
.build();
```
equals to
```js
[err, options] = new Validator()
.with(arg)
.arg("a").required.object
	.arg("b").required.object
		.arg("x").required.int
        .end
.end
.build();
```
## Notes
If object is optional and has no default value, then all sub-arguments would be omited (even if they have default value):
```js
let req = {
    body: {
    }
};
let [err, options] = new Validator().with(req.body)
    .arg('name').optional.string
    .arg('currency').optional.trim.string.default('RUB').exactly(3).toUpperCase
    .arg('address').optional.string
    .arg('description').optional.string
    .arg('latitude').optional.float
    .arg('longitude').optional.float
    .arg('settings').optional.object
        .arg('a').optional.int.default(100)
    .end
    .arg('deviceId').optional.string
    .compound.allOrNothing('latitude', 'longitude').build();
```
Here options equal to `{ currency: 'RUB' }`. If you want to build sub-arguments with default values, then set 
object default value to `{}`:
```js
[err, options] = new Validator().with(req.body)
.arg('name').optional.string
.arg('currency').optional.trim.string.default('RUB').exactly(3).toUpperCase
.arg('address').optional.string
.arg('description').optional.string
.arg('latitude').optional.float
.arg('longitude').optional.float
.arg('settings').optional.default({}).object
	.arg('a').optional.int.default(100)
.end
.arg('deviceId').optional.string
.compound.allOrNothing('latitude', 'longitude').build();
```
Here options = `{ currency: 'RUB', settings: { a: 100 } }`