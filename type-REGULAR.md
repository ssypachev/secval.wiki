# RegExp
`regular` uses RegExp to test string argument. Regular first tests argument as string, so you can use all string modifiers and post processors (see [type STRING](https://github.com/ssypachev/secval/wiki/type-STRING)):
```js
let arg = {
   a: "letter"
};
let [err, options] = new Validator()
.with(arg)
.arg("a").required.regular(/ett/i).min(1).max(10).toUpperCase.build();
```