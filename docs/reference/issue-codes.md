# Issue codes

Every code an `Issue` can carry, the default message of each source, the parameters a message closure receives, and the codes each schema accepts in `messages()`.

## Codes

| Code | Emitted by | When |
|---|---|---|
| `required` | every schema except `V::null()` | the value is `null` or absent (or a blank string with `coerce()`), and the schema has no default and no `optional()` |
| `invalid_type` | every schema except `V::mixed()`, `V::literal()`, `V::enum()` and `V::union()` | the value has the wrong type |
| `too_small` | `min`, `gt`, `gte`, `positive`, `nonnegative`, `between` (numbers), `nonempty` | the value, length or count is below the limit |
| `too_big` | `max`, `lt`, `lte`, `negative`, `nonpositive`, `between` (numbers) | the value, length or count is above the limit |
| `invalid_length` | `length` (strings and arrays) | the length or count is not the given number |
| `invalid_format` | `email`, `url`, `uuid`, `regex`, `startsWith`, `endsWith`, `includes` | the string does not match |
| `invalid_case` | `lowercase`, `uppercase` | the string has the wrong case |
| `not_multiple` | `multipleOf` | the number is not a multiple of the divisor |
| `not_finite` | `V::int()`, `V::float()`, `V::number()` | the value is `INF`, `-INF` or `NAN` |
| `invalid_date` | `V::date()` with `coerce()` | a string cannot be read as a date |
| `too_early` | `min`, `after` (dates) | the date is before the limit |
| `too_late` | `max`, `before` (dates) | the date is after the limit |
| `out_of_range` | `between` (dates) | the date is outside the range |
| `invalid_literal` | `V::literal()` | the value is not the given one |
| `invalid_enum_value` | `V::enum()` | the value is not one of the options |
| `unrecognized_keys` | `strict()` | the object has a key that is not in the shape; one issue per key, at the key's path |
| `invalid_union` | `V::union()` | no member passed and no member accepted the type |
| `custom` | `refine` | the function returned a falsy value |

## Messages of schema issues

These issues are created by the schema itself. Change their message with `messages()`. A closure receives the original input (before coercion) and the parameters below.

| Code | Default message | Closure parameters |
|---|---|---|
| `required` | `Value is required` | none |
| `invalid_type` | `Expected <expected>, received <received>`, where `<received>` is `get_debug_type()` of the input | `expected`, `received` |
| `not_finite` | `Expected finite number, received <INF\|-INF\|NAN>` | none |
| `invalid_date` | `Invalid date string` | `format` (`null` when no format is set) |
| `invalid_literal` | `Expected literal <value>` | `value` |
| `invalid_enum_value` | `Expected one of <values>` | `values` |
| `unrecognized_keys` | `Unrecognized key in object` | `key` |
| `invalid_union` | `Invalid input` | none |

Special `<received>` texts of `invalid_type`: `associative array` for `V::_array()`, `number outside the int range` for `V::int()` with a coerced string that does not fit, and the whole message `Expected object or associative array, received list` for `V::object()->coerce()` given a list.

## Messages of rules

Change these with the last argument of the rule method. A closure receives the value after normalization and the parameters below.

| Method | Default message | Closure parameters |
|---|---|---|
| string `min` | `Must be at least <length> characters` | `length` |
| string `max` | `Must be at most <length> characters` | `length` |
| string `length` | `Must be exactly <length> characters` | `length` |
| string `nonempty` | `String must not be empty` | none |
| `email` | `Invalid email address` | none |
| `url` | `Invalid URL` | none |
| `uuid` | `Invalid UUID` | none |
| `regex` | `Invalid format` | `pattern` |
| `startsWith` | `Must start with '<prefix>'` | `prefix` |
| `endsWith` | `Must end with '<suffix>'` | `suffix` |
| `includes` | `Must include '<substring>'` | `substring` |
| `lowercase` | `Must be all lowercase` | none |
| `uppercase` | `Must be all uppercase` | none |
| number `min`, `gte` | `Must be greater than or equal to <min>` | `min` |
| number `max`, `lte` | `Must be less than or equal to <max>` | `max` |
| `gt` | `Must be greater than <min>` | `min` |
| `lt` | `Must be less than <max>` | `max` |
| `positive` | `Must be a positive number` | `min` (`0`) |
| `negative` | `Must be a negative number` | `max` (`0`) |
| `nonnegative` | `Must be a non-negative number` | `min` (`0`) |
| `nonpositive` | `Must be a non-positive number` | `max` (`0`) |
| number `between` | `Must be between <min> and <max>` | `min`, `max` |
| `multipleOf` | `Must be a multiple of <divisor>` | `divisor` |
| date `min` | `Must be on or after <min>` | `min` (`DateTimeImmutable`) |
| date `max` | `Must be on or before <max>` | `max` (`DateTimeImmutable`) |
| `after` | `Must be after <min>` | `min` (`DateTimeImmutable`) |
| `before` | `Must be before <max>` | `max` (`DateTimeImmutable`) |
| date `between` | `Must be between <min> and <max>` | `min`, `max` (`DateTimeImmutable`) |
| array `min` | `Array must have at least <length> elements` | `length` |
| array `max` | `Array must have at most <length> elements` | `length` |
| array `length` | `Array must have exactly <length> elements` | `length` |
| array `nonempty` | `Array must not be empty` | none |
| `refine` | `Invalid value` | none (an empty array) |

Dates in default messages are in ATOM format (`2024-01-01T00:00:00+00:00`).

## Codes accepted by `messages()`

| Schema | Codes |
|---|---|
| `V::string()`, `V::boolean()`, `V::_array()` | `required`, `invalid_type` |
| `V::int()`, `V::float()`, `V::number()` | `required`, `invalid_type`, `not_finite` |
| `V::date()` | `required`, `invalid_type`, `invalid_date` |
| `V::object()` | `required`, `invalid_type`, `unrecognized_keys` |
| `V::union()` | `required`, `invalid_union` |
| `V::enum()` | `required`, `invalid_enum_value` |
| `V::literal()` | `required`, `invalid_literal` |
| `V::mixed()` | `required` |
| `V::null()` | `invalid_type` |

When a union reports a member's issues, those issues keep the member's messages.
