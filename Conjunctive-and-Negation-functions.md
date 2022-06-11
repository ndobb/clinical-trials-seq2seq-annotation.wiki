**Conjunctive functions**, `and()` and `or()`, are **used only as wrapper functions around `eq()`s**. 

**`neg()` is the only negation function**.

- [`and()`](#and)
- [`or()`](#or)
- [`neg()`](#neg)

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

## `or()`
`or()` indicates that one of two `eq()`s must be true. 

**Arguments** - 
- Two or more `eq()`s.

**Example** -
```js
'INC'

'-  Past or current infection .'

'-  eq(temporal_per(PAST)) or eq(temporal_per(PRESENT)) cond("infection") '

cond("infection")
  .temporality(
    or(
      eq(temporal_per(PAST)),
      eq(temporal_per(PRESENT))
    )
  )
```

## `neg()`
`neg()` indicates its arguments should not be true (i.e., are exclusion criteria) . 

**Arguments** - 
- One or more functions.

**Example** -
```js
'EXC'

'-  No history of hypertension .'

'-  neg() eq(temporal_per(PAST)) cond("hypertension") '

neg(
  cond("infection")
    .temporality(
      eq(temporal_per(PAST))
    )
)

```
