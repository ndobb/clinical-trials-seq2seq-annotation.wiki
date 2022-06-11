**Demographic functions**, alongside [Clinical functions](../wiki/clinical-functions), form the main part of criteria present in clinical trials eligibility descriptions. Demographics functions are used in the annotation to describe demographic traits of humans, such as (`age()`)(#age) or gender.

- [`and()`](#and)
- [`neg()`](#neg)
- [`or()`](#or)

## `and()`
`and()` indicates that two `eq()`s must both be true. 

**Arguments** - 
- Two or more `eq()`s.

**Example** -
```js
'INC'

'-  Past use of opioids in the preceding three months .'

'-  eq(temporal_per(PAST)) use of drug("opioids") in the eq(temporal_per(PAST), val("three"), temporal_unit(MONTH)) '

drug("opioids")
  .temporality(
    and(
      eq(temporal_per(PAST)),
      eq(temporal_per(PAST), val("three"), temporal_unit(MONTH))
    )
  )
```
