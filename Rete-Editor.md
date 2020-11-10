# Socket Types

| Color | Type |
|-------|------|
| ![#2965CC](https://via.placeholder.com/15/2965CC/000000?text=+) | number |
| ![#0F9960](https://via.placeholder.com/15/0F9960/000000?text=+) | boolean |
| ![#F29D49](https://via.placeholder.com/15/F29D49/000000?text=+) | string |
| ![#182026](https://via.placeholder.com/15/182026/000000?text=+) | date |
| :rainbow: | universal |

# Components

List:
- [Input](#input)
- [Output](#output)
- [Past](#past)
- [Comparison](#comparison)
- [Conversion](#conversion)
- [Inject](#inject)
- [IsEmpty](#isempty)
- [Logger](#logger)
- [Operation](#operation)
- [PID Controller](#pid-controller)
- [Rounding](#rounding)
- [Switch](#switch)
- [Trigonometric](#trigonometric)
- [Viewer](#viewer)

### Input

| Input | Type | Output | Type |
|---|---|---|---|
| | | device fields | field type |

### Output

| Input | Type | Output | Type |
|---|---|---|---|
| device fields | field type | | |

### Past

| Input | Type | Output | Type |
|---|---|---|---|
| | | device fields | field type |

### Comparison

Options:
- Minimum
- Maximum
- Less Than
- Greater Than

| Input | Type | Output | Type
|---|---|---|---|
| Value 1 | number | Value 1 | number |
| Value 2 | number | | |

### Conversion

Options:
- Boolean
- String
- Numeric
- Date

|Options| Input | Type | Output | Type
|---|---|---|---|---|
| Boolean | Value | universal | Value | boolean |
| String | Value | universal | Value | string |
| Numeric | Value | universal | Value | number |
| Date | Value | universal | Value | date |

### Inject

Options:
- Boolean
- String
- Numeric
- Date

|Options| Input | Type | Output | Type
|---|---|---|---|---|
| Boolean | Value | boolean| Value | boolean |
| String | Value | string | Value | string |
| Numeric | Value | number | Value | number |
| Date | Value | date | Value | date |

### IsEmpty

| Input | Type | Output | Type
|---|---|---|---|
| Value | universal | Value | boolean |

### Logger

| Input | Type | Output | Type
|---|---|---|---|
| Mute | boolean | | |
| Message | string | | |

### Logger

| Input | Type | Output | Type
|---|---|---|---|
| Mute | boolean | | |
| Message | string | | |

### Operation

Options:
- Add
- Subtract
- Multiply
- Divide

| Input | Type | Output | Type
|---|---|---|---|
| Value 1 | number | Value | number |
| Value 2 | number | | |

### PID Controller

| Input | Type | Output | Type
|---|---|---|---|
| Input | number | Output | number |
| Time | date| Error | number |
| Last Time | date| Sum Error | number |
| Proportional | number | | |
| Integral | number | | |
| Derivative | number | | |
| Set Point | number | | |
| Last Error | number | | |
| Last Sum Error | number | | |

### Rounding

Options:
- Round
- Floor
- Cell

| Input | Type | Output | Type
|---|---|---|---|
| Value | number | Value | number |


### Switch

| Input | Type | Output | Type
|---|---|---|---|
| Condition | boolean | Value | universal |
| Is True | universal | | |
| Is False | universal | | |

### Trigonometric

Options:
- Sine
- Cosine
- Tangent

| Input | Type | Output | Type
|---|---|---|---|
| Value| number | Value | number |

### Viewer

| Input | Type | Output | Type
|---|---|---|---|
| Value | universal | | |

