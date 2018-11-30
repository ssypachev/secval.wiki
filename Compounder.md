# Compounder
## `compound`
`compound` method creates new `Compounder` object which is used to test correlations between defined arguments. Note that default values __do not__ affect the result!
```js
let arg = {
    a: 1,
    b: 2,
    c: 3
};
let [err, options] = new Validator()
.with(arg)
.arg("a").optional.int
.arg("b").optional.int
.arg("c").optional.int
.compound
.allOrNothing("a", "b", "c")
.build();
```
## Usage
Compounder starts with top-level object. To access nested values use dot notation:
```js
let [err, options] = new Validator()
.with({
    location: {
	longitude: 12.12
    }
}).arg('location').object
    .arg('latitude').optional.float
    .arg('longitude').optional.float
.end
.compound.allOrNothing('location.latitude', 'location.longitude')
.build();
		
chai.expect(err).not.to.be.null;
```
### allOrNothing
`allOrNothing(...args)` or `allOrNothing(Array)` expects that all parameters were defined or all of them were not defined.

In this example client must specify location. Client can omit latitude and longitude. But if latitude is presented then longitude must be presented too, and vice versa:
```js
let [err, options] = new Validator().with(req.body)
.arg('name').required.string
.arg('currency').required.string.exactly(3).toUpperCase
.arg('address').required.string
.arg('description').required.string
.arg('latitude').optional.float
.arg('longitude').optional.float
.compound.allOrNothing('latitude', 'longitude').build();
```
### atLeast
`atLeast(numberOfEntries: number, ...args)` - at least `numberOfEntries` of arguments were defined. If number is greater or equals the length of argument, then TypeError would be thrown.
### exact
`exact(numberOfEntries: number, ...args)` - exact `numberOfEntries` should be defined
### any
`any(...args)` at least one of arguments must be defined. `any` equals to `atLeast(1, ...)`, but faster.