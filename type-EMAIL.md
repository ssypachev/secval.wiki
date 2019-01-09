# Email validation

Email validation implemented with [email-validator](https://www.npmjs.com/package/email-validator). Email first tests argument as string validator, so you can use all string modifiers and post processors (see [type STRING](https://github.com/ssypachev/secval/wiki/type-STRING)):

```js
let arg = {
    a: 'test@mail.com'
};

let [err, options] = new Validator()
.with(arg)
.arg('a').required.email.toLowerCase.build();
```