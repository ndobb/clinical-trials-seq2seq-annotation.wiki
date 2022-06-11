**Demographic functions**, alongside [Clinical functions](../wiki/clinical-functions), form the main part of criteria present in clinical trials eligibility descriptions. Demographics functions are used in the annotation to describe demographic traits of humans, such as [`age()`](#age) or gender.

- [`adult()`](#adult)
- [`age()`](#age)
- [`child()`](#child)
- [`ethnic()`](#ethnic)
- [`family_member()`](#family_member)
- [`female()`](#female)
- [`male()`](#male)

## `adult()`
`adult()` represents a criterion for adult patients (i.e., over 18 years of age). 

**Arguments** - 
- No arguments.

**Example** -
```js
'INC'

'adult patients ( age 18 and above ) who admitted to burn unit during sampling period'

'adult() patients ( eq(op(GTEQ),val("18")) ) who enc(INPATIENT) to loc(unit("burn unit")) 
 during sampling period'

intersect(
  adult()
    .equiv(
      age().num_filter(eq(op(GTEQ), val("18")))
    ),
  enc(INPATIENT)
    .loc(unit("burn unit"))
)
```


## `age()`
`age()` represents an criterion for age. 

**Arguments** - 
- No arguments.

**Example** -
```js
'INC'

'-  Patients aged 21 years or younger at the time of enrollment on this study of any gender , 
    race or ethnicity .'

'-  Patients age() eq(val("21"), temporal_unit(YEAR), op(LTEQ)) at the time of enrollment on 
    this study of any gender , race or ethnicity .'

age()
  .num_filter(
    eq(val("21"), temporal_unit(YEAR), op(LTEQ))
  )
```
