# Decimal

Decimal string representing decimal number.

```js
let arg = {
    a: "123.456"
};
let [err, options] = new Validator()
.with(arg)
.arg('a').required.decimal(3,3).build();
```

## Usage

Decimal __is not__ SQL-like decimal. 
### decimal(L, R)
`decimal(L, R)` - L - max number of digits left to separator, R - max number of difits right to separator. Separator is either `.` or `,`.

## Modifiers

### dot
`dot` - to use dot as separator
### comma
`comma` - to use comma as separator

```js
let arg = {
    a: "123.456"
};
let [err, options] = new Validator()
.with(arg)
.arg('a').required.decimal(3,3).comma.build(); //error, must use comma
```
_Note_ when neihter `comma` or `dot` specified, then both comma and dot can be used.

## post-processor
### toDot
`toDot` - substitute separator to dot in output
### toComma
`toComma` - substitute separator to comma in output

```js
let arg = {
    a: "123.456"
};
let [err, options] = new Validator()
.with(arg)
.arg('a').required.decimal(3,3).toComma.build();

chai.expect(err).to.be.null;
chai.expect(options.a).to.equal('123,456');
```

### padEnd
`padEnd` - pad end with trailing zeros to `R` number of digits
```js
let arg = {
    a: "123,456"
};
let [err, options] = new Validator()
.with(arg)
.arg('a').required.decimal(3,7).padEnd.build();

chai.expect(err).to.be.null;
chai.expect(options.a).to.equal("123,4560000");
```
### cropEnd
`cropEnd` - to crop extra digits right to separator
```js
let arg = {
    a: "123,456789"
};
let [err, options] = new Validator()
.with(arg)
.arg('a').required.decimal(3,3).cropEnd.build();

chai.expect(err).to.be.null;
chai.expect(options.a).to.equal("123,456");
```

