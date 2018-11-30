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