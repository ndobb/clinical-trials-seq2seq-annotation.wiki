- [`intersect()`](#intersect)
- [`union()`](#union)

## `intersect()`
`intersect()` indicates that every one of its arguments must be true.

**Arguments** - 
- Two or more functions.

**Example** -
```js
'EXC'

'-  Chronic kidney disease with a Glomerular Filtration Rate < 50 ml / min'

'-  chronic() cond("kidney disease") with a lab("Glomerular Filtration Rate") 
    eq(op(LT), val("50"), unit("ml"), per(MINUTE))'

intersect(
    cond("kidney disease")
        .chronic(), 
    lab("Glomerular Filtration Rate")
        .num_filter(
            eq(op(LT), val("50"), unit("ml"), per(MINUTE))
        )
)
```

## `union()`
`union()` indicates that *at least one* of its arguments must be true.

**Arguments** - 
- Two or more functions.

**Example** -
```js
'EXC'

'-  prior immunotherapy or treatment with another anti PD - 1 agent besides nivolumab'

'-  eq(temporal_per(PAST)) proc("immunotherapy") or proc() with other 
    drug("anti PD - 1 agent") except() drug("nivolumab")'

union(
    proc("immunotherapy"),
    drug("anti PD - 1 agent")
        .except(
            drug("nivolumab")
        )
)
    .temporality(
        eq(temporal_per(PAST))
    )
```