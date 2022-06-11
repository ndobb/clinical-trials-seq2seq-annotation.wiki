**Conjunctive functions** are the core of the LCT Logical Form Annotation, corresponding to biomedical measurements and physiological phenomena common in clinical trials criteria.

**Arguments** - arguments to clinical functions are generally quoted text, e.g., `cond("diabetes")`. (The exception to this is `allergy()`, which can alternatively take `drug()` or `proc()` as arguments). Clinical functions which have no arguments, such as `cond()` or `proc()` indicate non-specific functions and thus have no arguments.

- [`allergy()`](#allergy)
- [`clin_score()`](#clin_score)
- [`cond()`](#cond)
- [`drug()`](#drug)
- [`enc()`](#enc)
- [`lab()`](#lab)
- [`measurement()`](#measurement)
- [`proc()`](#proc)
- [`obs()`](#obs)
- [`social_habit()`](#social_habit)
- [`vital()`]()

## `allergy()`
`allergy()` represent allergies to a drug or other object or thing.

**Arguments** - 
- Quoted Text, e.g., `allergy("pollen")`, **or**
- A `drug()` or `proc()`.

**Example** -
```js
'EXC'

'-  Allergy or contraindication to the use of morphine'

'-  allergy() or contraindication() to the use of drug("morphine")'

union(
    allergy(
        drug("morphine")
    ),
    contraindication(
        drug("morphine")
    )
)
```