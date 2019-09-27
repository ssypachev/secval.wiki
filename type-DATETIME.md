# Datetime

Datetime use `moment.js` for parsing and validation. By default, returns `moment` object.
## Usage
```js
let arg = {
    d: "2018-04-04 00:11:22"
};
let [err, options] = new Validator()
.with(arg).arg('d').datetime.build();
```
## Modifiers
### min
`min(string)` - min date
```js
let arg = {
    d: "2018-04-04 00:11:22"
};
let [err, options] = new Validator()
.with(arg).arg('d').datetime.js.min('2018-03-04 00:11:22').build();
```
### max
`max(string)` - max date
### js
`js` - returns js native `Date` object.
```js
new Validator().with(arg).arg('d').datetime.js.build();
```
### output
`output(formatString)` returns string formatted with `formatString` argument
```js
let [err, options] = new Validator().with(arg).arg('d').datetime.output('YYYY-MM-DD 11:11:11').build();
```
### format
`format(string)` - format for __input__ string, and all modifier strings. __Not__ for output. `format` uses `moment.js` string tokens (see [docs](https://momentjs.com/docs/#/parsing/string-format/))
```js
let arg = {
    d: "2018-04-04 00:11:22"
};
let [err, options] = new Validator()
.with(arg).arg('d').datetime.format('YY-MM-DD').js.build();
		
chai.expect(err).not.to.be.null;
```
`format` uses strict `isValid` validation method from `moment.js`