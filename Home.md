
## `cond()` - Conditions

Example:
```js
'- Type 1 or Type 2 Diabetes'

'- mod("Type 1") or mod("Type 2") cond("Diabetes")'

cond("Diabetes")
  .mod("Type 1")
  .mod("Type 2")
```

Methods:
  - `mod`
  - `found_by`
  - `treated_by`