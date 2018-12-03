# Array type validation
Validate array type.
## modifiers
### min
`min(number)` - min length of array (including 0)
```js
let arg = {
	a: [1,2,3]
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.array.min(1).build();
		
chai.expect(err).to.be.null;
chai.expect(options).not.to.be.null;
chai.expect(options.a).to.be.an("array");
chai.expect(options.a.length).to.equal(3);
```
### max
`max(number)`
### between
`between(number)`
### exactly
`exactly(number)` - exact length of array
```js
let arg = {
    a: [1,2,3,4,5,6,7,8]
};
let [err, options] = new Validator()
.with(arg).arg("a").required.array.exactly(8).build();
		
chai.expect(err).to.be.null;
chai.expect(options).not.to.be.null;
chai.expect(options.a).to.be.an("array");
chai.expect(options.a.length).to.equal(8);
```