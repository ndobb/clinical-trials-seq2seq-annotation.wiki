# The Leaf Clinical Trials Logical Form Annotation Task 

## Functions

### Clinical
- [`allergy()`]()
- [`clin_score()`]()
- [`cond()`]()
- [`drug()`]()
- [`lab()`]()
- [`proc()`]()
- [`obs()`]()
- [`survey_or_questionnaire()`]()
- [`vital()`]()

### Conjunctive
- [`and()`]()
- [`or()`]()

### Sequential
- [`after()`]()
- [`before()`]()
- [`during()`]()
- [`seq()`]()

### Set Operations
- [`intersect()`]()
- [`union()`]()

### Temporal or Numeric
- [`eq()`]()

### Other
- [`insur()`]()

## Methods
- [`.duration()`]()
- [`.equiv()`]()
- [`.mod()`]()
- [`.num_filter()`]()
- [`.temporality()`]()

Example:
```js
'- Type 1 or Type 2 Diabetes'

'- mod("Type 1") or mod("Type 2") cond("Diabetes")'

cond("Diabetes")
  .mod("Type 1")
  .mod("Type 2")
```