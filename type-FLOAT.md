## float
Float validator. Casts to number (if you need decimals with arbitrary length see [type DECIMAL](https://github.com/ssypachev/secval/wiki/type-DECIMAL)).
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
```js
let arg = {
    a: "12.34"
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("float").min(10).build();
		
chai.expect(err).to.be.null;
chai.expect(options).not.to.be.null;
chai.expect(options.a).to.equal(12.34);
```
### max
`max(number)`
### between
`between(number, number)`
```js
let arg = {
	a: "12.34"
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("float").between(1, 2).build();
		
chai.expect(err).not.to.be.null;
chai.expect(options).to.be.null;
```
### strict
`strict` - should be of type number
