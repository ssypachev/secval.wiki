# RegExp
`regular` uses RegExp to test string argument. Regular uses standard `test` method. Regular first tests argument as string validator, so you can use all string modifiers and post processors (see [type STRING](https://github.com/ssypachev/secval/wiki/type-STRING)):
```js
let arg = {
   a: "letter"
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.regular(/ett/i).min(1).max(10).toUpperCase.build();
```
## Usage
One can use both `regular(RegExp)` or `ofType('regular').operator(RegExp)`:
```js
new Validator().with(arg).arg("a").required.ofType('regexp').operator(/ett/i).build();
```