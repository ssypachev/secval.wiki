# bool
Validate against boolean
```js
let arg = {
    a: true
};
let [err, options] = new Validator().with(arg)
.arg("a").required.bool.build();
```
Any boolean-like variables would be cast to boolean. For example
```js
let arg = {
    a: "True"
};
let [err, options] = new Validator().with(arg)
.arg("a").required.bool.build();

//here options.a === true
```
## Modifiers
### strict
`strict` - set strict mode. Only true & false:
```js
let arg = {
    a: "True"
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("bool").strict.build();
		
chai.expect(err).not.to.be.null;
chai.expect(options).to.be.null;
```
### ignorecase
`ignorecase` - ignorecase true false comparisson
```js
let arg = {
	a: "True"
};
let [err, options] = new Validator().with(arg)
.arg("a").required.ofType("bool").ignorecase.build();
		
chai.expect(err).to.be.null;
chai.expect(options).not.to.be.null;
chai.expect(options.a).to.be.true;
```