# UUID
`uuid` tests variable to match RFC4122 uuid version 1, 3, 4, 5, or generic UUID 
## Usage
Set version with `v1`, `v3`, `v4` or `v5` methods to test against particular version of UUID:
```js
let [err, options] = new Validator()
.arg('u', x).required.uuid.v4.toUpperCase.build();
```
If version is not defined, then generic validator is used:
```js
const uuid1 = require ('uuid/v1');

let x = uuid1();
let [err, options] = new Validator()
.arg('u', x).required.uuid.build();
```
`uuid` uses same pre and post processors, as string type.