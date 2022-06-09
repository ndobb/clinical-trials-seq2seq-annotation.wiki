**Clinical functions** are the core of the LCT Logical Form Annotation, corresponding to biomedical measurements and physiological phenomena common in clinical trials criteria.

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
- [`survey_or_questionnaire()`](#survey_or_questionnaire)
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

## `clin_score()`
`clin_score()` represents clinical scoring systems by which a patient is scored by.

**Arguments** - 
- Quoted Text, e.g., `clin_score("Eastern Cooperative Oncology Group")`

**Example** -
```js
'EXC'

'-  Heart failure NYHA class III or IV ,'

'-  cond("Heart failure") clin_score("NYHA") class eq(val("III"), val("IV")) ,'

union(
    cond("Heart failure"),
    clin_score("NYHA")
        .num_filter(
            eq(val("III"), val("IV"))
        )
)
```

## `cond()`
`cond()` are **conditions**, illnesses, or any other kind of afflictions patients may have.

**Arguments** - 
- Quoted Text, e.g., `cond("hypertension")`, **or**
- A function with no arguments is also acceptable and means a general reference to *any* condition.

**Example** -
```js
'- Type 1 or Type 2 Diabetes diagnosed in the past 2 years'

'- mod("Type 1") or mod("Type 2") cond("Diabetes") eq(temporal_per(PAST), val("2"), temporal_unit(YEAR))'

cond("Diabetes")
  .mod("Type 1")
  .mod("Type 2")
  .temporality(
     eq(temporal_per(PAST), val("2"), temporal_unit(YEAR))
  )
```

## `drug()`
`drug()` represents medications given to a patient.

**Arguments** - 
- Quoted Text, e.g., `drug("psychotropic medications")`, **or**
- A function with no arguments is also acceptable and means a general reference to *any* drug.

**Example** -
```js
'EXC'

'-  Current use of psychotropic medications .'

'-  eq(temporal_per(PRESENT)) use of drug("psychotropic medications") .'

drug("psychotropic medications")
    .temporality(
        eq(temporal_per(PRESENT))
    )
```

## `enc()`
`enc()` represents encounters at a clinic or hospital.

**Arguments** - 
- An all-caps enum-like value of one of the following:
  - `INPATIENT`
  - `OUTPATIENT`
  - `EMERGENCY`
  - `TRANSFER`
  - `REFERRAL`

**Example** -
```js
'INC'

'adult patients ( age 18 and above ) who admitted to burn unit during sampling period'

'adult() patients ( eq(op(GTEQ),val("18")) ) who enc(INPATIENT) to loc(unit("burn unit")) during sampling period'

intersect(
    adult()
        .equiv(
            age().num_filter(eq(op(GTEQ), val("18")))
        ),
    enc(INPATIENT)
        .loc(unit("burn unit"))
)
```