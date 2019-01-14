## Validator

Validator creates new parent `Validator` object. Each `arg` call adds new `Variable` to parent set. So, there is no dependence on order of modifiers.

## Object

Each `object` type creates new nested validator with it's own set of variables. Also, it adds all new variable names to upper parent variable set. So, all names are accessible in compounder with dot notation.

## Variable

Each `Variable` object has it's own set of flags and operators

## Compounder

Compounder creates new `Compounder` object. For each new compounder use `compounder` keyword again.

## build
`build` call recursively validates all variables, nested validators and compounders. It sets `err` array of errors and `options` object of variables with given names. If any error exists then `options` is null. Well, there is no problems to return all extracted variables, it just not implemented.