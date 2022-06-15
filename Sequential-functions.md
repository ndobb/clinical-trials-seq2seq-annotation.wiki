- [`after()`](#after)
- [`before()`](#before)
- [`during()`](#during)
- [`seq()`](#seq)

## seq()
`seq()` is a wrapper function which should be used for any case where one criterion depends temporally on another.

**Arguments** - 
1. The "anchor" function representing the first event.
2. A `before()`, `during()`, or `after()` function represents the next event in the sequence.

**Example** -
```js
'INC'

'-  Present to Stanford Emergency Department as a trauma with a major operative 
    lower extremity injury'

'-  enc() to loc(hosp("Stanford Emergency Department")) as a obs("trauma") with a 
    mod("major operative lower extremity") obs("injury")'

seq(
    enc().loc(hosp("Stanford Emergency Department")),
    during(
        obs("trauma")
    ),
    during(
        obs("injury")
            .mod("major operative lower extremity")
    )
)
```

## after()
TODO

**Arguments** - 
TODO

**Example** -
```js
TODO
```

## before()
TODO

**Arguments** - 
TODO

**Example** -
```js
TODO
```

## during()
TODO

**Arguments** - 
TODO

**Example** -
```js
TODO
```