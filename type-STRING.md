# string
String validator. Validate against string.
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.ofType("string").build();
		
chai.expect(options.a).to.equal("somestring");
```
## Modifiers
### min
`min(number)` - minimal length
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.ofType("string").min(7).build();
```
### max
`max(number)` - maximal length
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.ofType("string").max(50).build();
```
### between
`between(number, number)` - sets min and max length
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.ofType("string").between(7, 50).build();
```
### strict
`strict` - argument should be of type string:
```js
let [err, options] = new Validator()
.arg("a", 123).required.string.strict.build();

chai.expect(err).not.to.be.null;

[err, options] = new Validator()
.arg("a", 123).required.string.build();

chai.expect(options.a).to.equal("123");
```
### exactly
`exactly(number)` - exact length of string
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.string.exactly(3).build();
		
chai.expect(err).not.to.be.null;
		
[err, options] = new Validator()
.arg("a", "lol").required.string.exactly(3).build();
		
chai.expect(err).to.be.null;
```
### lowercase
`lowercase` - string should be lowercase
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.string.lowercase.build();
		
chai.expect(err).to.be.null;
```
### uppercase
`uppercase` - string should be uppercase
```js
[err, options] = new Validator()
.arg("a", "SOMESTRING").required.string.uppercase.build();
		
chai.expect(err).to.be.null;
```
## Pre-process
### trim
`trim` - trim string
```js
let [err, options] = new Validator()
.arg("a", "  somestring  ").required.ofType("string").trim.build();
		
chai.expect(options.a).to.equal("somestring");
```
## Post-process
### toLowerCase
`toLowerCase` - transform string to lowercase
```js
let [err, options] = new Validator()
.arg("a", "somestring").required.string.toUpperCase.build();
		
chai.expect(err).to.be.null;
chai.expect(options.a).to.equal("SOMESTRING");
```
### toUpperCase
`toUpperCase` - transform string to uppercase
```js
[err, options] = new Validator()
.arg("a", "loL").required.string.toLowerCase.build();
		
chai.expect(options.a).to.equal("lol");
```