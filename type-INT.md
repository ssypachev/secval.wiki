# int
Integer validator. Validate against integer of arbitrary length, but cast to int, so you should take care of messes with overflow.
```js
let arg = {
    a: "apples"
};
let [err, options] = new Validator()
    .with(arg)
    .arg("a").required.int.build();

chai.expect(err).not.to.be.null;
chai.expect(options).to.be.null;
```
## Modifiers
### unsigned
`unsigned` - argument greater or equals to 0:
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.int.unsigned.build();
```
### min
`min(number)` - minimal integer value
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.int.min(3).build();
```
### max
`max(number)` - maximal integer value
```js
let arg = {
    a: 100500
};
let [err, options] = new Validator().with(arg)
.arg("a").required.int.max(100).build();
```
### between
`between(number, number)` - sets min and max value. First argument must be less than second.
```js
let some = 100;
let [err, options] = new Validator()
.arg("a", some).required.int.between(3, 3000).build();
```
### strict
`strict` - type should be of type number:
```js
arg = {
    a: "100500"
};
[err, options] = new Validator().with(arg)
.arg("a").required.int.strict.build();
		
chai.expect(err).not.to.be.null;
chai.expect(options).to.be.null;
```