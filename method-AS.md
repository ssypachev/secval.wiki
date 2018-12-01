# as
`as(string)` renames argument:
```js
let arg = {
    a: 100
};
let [err, options] = new Validator()
.with(arg).arg('a').as('b').required.int.build();
		
/*
options === {
    b: 100
}
*/
```
With objects `as` should be used before type declaration, for example
```js
let arg = {
    a: 100,
    b: {
	c: "street"
    }
};
let [err, options] = new Validator()
.with(arg)
.arg('a').as('b').required.int
.arg('b').as('internals').object
    .arg('c').required.string.build();
		
chai.expect(err).to.be.null;
chai.expect(options).to.deep.equal({
    b: 100,
    internals: {
        c: "street"
    }
});
```