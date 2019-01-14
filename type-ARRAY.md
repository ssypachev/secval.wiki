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
`between(min, max)`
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
## Post-processing
### sort
`sort()` - sort with default `sort`
```js
let arg = {
    a: [1,3,2]
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.array.sort().build();
```
`sort(function)` - sort with function
```js
let arg = {
    a: ["1","3","2"]
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.array.sort((a, b) => {
	return ( a < b ? -1 : ( a > b ? 1 : 0 ) ); 
}).build();
		
chai.expect(options.a).to.be.an('array');
chai.expect(options.a).to.deep.equal(["1","2","3"]);
```