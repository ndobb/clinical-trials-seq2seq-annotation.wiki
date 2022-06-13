- [`.duration()`](#duration)
- [`.equiv()`](#equiv)
- [`.except()`](#except)
- [`.loc()`](#loc)
- [`.mod()`](#mod)
- [`.num_filter()`](#num_filter)
- [`.pol()`](#pol)
- [`.possible()`](#possible)
- [`.temporality()`](#temporality)
- [`.severity()`](#severity)

## .duration()
`.duration()` represents a temporal filter describing a duration of time.

**Arguments** - 
- An `eq()`, `and()`, or `or()`.

**Example** -
```js
'INC'

'-  Patients suffering from chronic pain due to tennis elbow for at least 3 months'

'-  Patients suffering from chronic() obs("pain") due to cond("tennis elbow") for eq(op(GTEQ), val("3"), temporal_unit(MONTH))'

cond("tennis elbow")
    .chronic()
    .duration(
        eq(op(GTEQ), val("3"), temporal_unit(MONTH))
    )
```

## .equiv()
`.equiv()` represents an abbreviation, example, or criterion which should be equivalent.

**Arguments** - 
- One or more functions.

**Example** -
```js
'INC'

'-  Prepubertal children 2 to < 12 years old ( i . e . , before 12 th birthday )'

'-  Prepubertal child() eq(val("2"), op(BETWEEN), op(LT), val("12"), temporal_unit(YEAR)) age() ( i . e . , before eq(op(LT), val("12")) th age() )'

intersect(
    child(), 
    age()
        .num_filter(
            eq(val("2"), op(BETWEEN), op(LT), val("12"), temporal_unit(YEAR))
        )
        .equiv(
            age()
                .eq(op(LT), val("12"))
        )
)
```

## .except()
`.except()` represents an exception to a criterion.

**Arguments** - 
- One or more functions.

**Example** -
```js
'EXC'

'-  greater than mild substance use disorder on drugs other than alcohol , nicotine , and marijuana'

'-  eq(op(GT), severity(MILD)) cond("substance use disorder") on drug() except() drug("alcohol") , drug("nicotine") , and drug("marijuana")'

cond("substance use disorder")
    .using(
        drug()
            .except(
                drug("alcohol"), 
                drug("nicotine"), 
                drug("marijuana")
            )
    )
    .severity(
        eq(op(GT), val(MILD))
    )
```

## .loc()
`.loc()` represents a location.

**Arguments** - 
- A quoted string, e.g., `loc("Vermont")`, **or**
- A `hosp()`, `res()`, `clinic()`, or `unit()`

**Example** -
```js
'EXC'

'4.  patients transferred from other acute care hospitals ;'

'4.  patients enc(TRANSFER) from other loc(hosp("acute care hospitals")) ;'

enc(TRANSFER)
    .loc(hosp("acute care hospitals"))
```