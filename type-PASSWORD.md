# Password validator

Password (at least) tests input to be alphanumeric.

```js
let arg = {
    a: 'asd123a'
};
let [err, options] = new Validator()
.with(arg).arg('a').required.min(7).password.build();
```

Password first tests argument as string validator, so you can use all string modifiers and post processors (see [type STRING](https://github.com/ssypachev/secval/wiki/type-STRING)).

## Modifiers
### upperlower
`upperlower` - password must contain at least one uppercase and one lowercase letter

```js
let arg = {
    a: 'asdQ1wea'
};
let [err, options] = new Validator()
.with(arg).arg('a').required.min(7).password.upperlower.build();
```
### specialchars
`specialchars` - password must contain special chars, hence `@$!%*#?&`
```js
let arg = {
    a: 'qwee@yu'
};
let [err, options] = new Validator()
.with(arg).arg('a').required.min(7).password.specialchars.build();

chai.expect(err).not.to.be.null;
```