# Schemas

Every factory of `Esliph\Validator\V` and the methods of the schema it returns. Each table has the same columns: the method, its parameters, the issue code it can produce and an example.

Every method returns a new schema and leaves the one it was called on unchanged. Every rule method (a method with an issue code) takes an optional last argument `$message`, a string or a `Closure(mixed $value, array $params): string`, that replaces its default message; the tables leave it out. Default messages and closure parameters are in [Issue codes](issue-codes.md).

## Methods of every schema

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `parse` | `mixed $value` | none; throws `ValidatorException` | `V::string()->parse('a')` |
| `safeParse` | `mixed $value` | none; returns a `ParseResult` | `V::string()->safeParse('a')` |
| `isValid` | `mixed $value` | none; returns a `bool` | `V::string()->isValid('a')` |
| `optional` | none | none | `V::string()->optional()` |
| `_default` | `mixed $value`: a value, or a `Closure` called on every parse | none | `V::int()->_default(0)` |
| `refine` | `Closure $callable`: receives the value, returns a truthy value when valid | `custom` | `V::int()->refine(fn(int $n): bool => $n > 0)` |
| `transform` | `Closure $callable`: receives the value, returns the new value | none | `V::string()->transform(fn(string $s): int => strlen($s))` |
| `messages` | `array $messages`: issue code => string or `Closure(mixed $value, array $params): string` | none | `V::string()->messages(['required' => 'Name is required'])` |
| `apply` | `Closure $callable`: receives the schema, returns a schema | none | `V::string()->apply(fn($s) => $s->min(1))` |

`parse`, `safeParse` and `isValid` are described in [Results and errors](results-and-errors.md).

- `optional()`: `null` passes and the result is `null`. In an object, an absent key stays absent in the result.
- `_default()`: `null` or an absent key is replaced by the value. An object default is cloned on every parse; an enum case is not. The default is not converted by `coerce()`.
- `refine()`: runs after the type check and after every child passed. Every `refine` runs, and every failure is reported.
- `transform()`: runs after every rule passed, in the order the transforms were added.
- `messages()`: accepts only the codes listed for the schema in [Issue codes](issue-codes.md#codes-accepted-by-messages). Another code, or a value that is not a string or a `Closure`, throws `InvalidArgumentException`.

## Coercion

`coerce()` takes no parameters. It exists on the schemas below. Coercion runs before every other step and never fails by itself: a value it cannot convert reaches the type check unchanged.

| Schema | Converts | Blank string (`''` or whitespace only) |
|---|---|---|
| `V::string()` | an int, a finite float or a `Stringable` to a string | stays a string |
| `V::int()` | a string matching `/^[+-]?\d+$/` that fits in an int | missing (`null`) |
| `V::float()` | a numeric string (decimal or exponent notation) to a float | missing |
| `V::number()` | a numeric string to an int when it has no `.`, `e` or `E` and fits, otherwise to a float | missing |
| `V::boolean()` | `1`, `0`, and the strings `true`, `false`, `1`, `0`, `on`, `off`, `yes`, `no` (trimmed, any case) | missing |
| `V::date()` | an int timestamp; a string read by `format()`, or by `new DateTimeImmutable()` when no format is set | missing |
| `V::object()` | a JSON object string; an associative array | missing |
| `V::_array()` | a JSON array string | missing |

Children of an object or array schema are not coerced unless they call `coerce()` themselves.

## `V::string()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::string` | none | `invalid_type`, `required` | `V::string()` |
| `min` | `int $length` | `too_small` | `V::string()->min(2)` |
| `max` | `int $length` | `too_big` | `V::string()->max(10)` |
| `length` | `int $length` | `invalid_length` | `V::string()->length(5)` |
| `nonempty` | none | `too_small` | `V::string()->nonempty()` |
| `email` | none | `invalid_format` | `V::string()->email()` |
| `url` | none | `invalid_format` | `V::string()->url()` |
| `uuid` | none: any version and the nil UUID | `invalid_format` | `V::string()->uuid()` |
| `regex` | `string $pattern` | `invalid_format` | `V::string()->regex('/^[a-z]+$/')` |
| `startsWith` | `string $prefix` | `invalid_format` | `V::string()->startsWith('ab')` |
| `endsWith` | `string $suffix` | `invalid_format` | `V::string()->endsWith('yz')` |
| `includes` | `string $substring` | `invalid_format` | `V::string()->includes('mid')` |
| `lowercase` | none | `invalid_case` | `V::string()->lowercase()` |
| `uppercase` | none | `invalid_case` | `V::string()->uppercase()` |
| `trim` | none | none | `V::string()->trim()` |
| `toLowerCase` | none | none | `V::string()->toLowerCase()` |
| `toUpperCase` | none | none | `V::string()->toUpperCase()` |
| `coerce` | none | none | `V::string()->coerce()` |

`trim`, `toLowerCase` and `toUpperCase` change the string before the rules run, in the order they were called. The rules, their messages and the result see the changed string. A `required` or `invalid_type` issue quotes the original input. Lengths are counted in characters (UTF-8).

`min`, `max` and `length` throw `InvalidArgumentException` for a negative length; `regex` throws it for an invalid pattern.

## `V::int()`, `V::float()` and `V::number()`

`V::int()` accepts integers. `V::float()` accepts floats and integers, and returns a float. `V::number()` accepts both and keeps the type. The three share the methods below. `INF`, `-INF` and `NAN` fail with `not_finite`.

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::int` | none | `invalid_type`, `not_finite`, `required` | `V::int()` |
| `V::float` | none | `invalid_type`, `not_finite`, `required` | `V::float()` |
| `V::number` | none | `invalid_type`, `not_finite`, `required` | `V::number()` |
| `min` | `int\|float $min`: inclusive | `too_small` | `V::int()->min(1)` |
| `max` | `int\|float $max`: inclusive | `too_big` | `V::int()->max(10)` |
| `gt` | `int\|float $min`: exclusive | `too_small` | `V::int()->gt(0)` |
| `gte` | `int\|float $min`: inclusive | `too_small` | `V::int()->gte(0)` |
| `lt` | `int\|float $max`: exclusive | `too_big` | `V::int()->lt(100)` |
| `lte` | `int\|float $max`: inclusive | `too_big` | `V::int()->lte(100)` |
| `positive` | none: `> 0` | `too_small` | `V::int()->positive()` |
| `negative` | none: `< 0` | `too_big` | `V::int()->negative()` |
| `nonnegative` | none: `>= 0` | `too_small` | `V::int()->nonnegative()` |
| `nonpositive` | none: `<= 0` | `too_big` | `V::int()->nonpositive()` |
| `between` | `int\|float $min`, `int\|float $max`: both inclusive | `too_small`, `too_big` | `V::int()->between(1, 10)` |
| `multipleOf` | `int\|float $divisor` | `not_multiple` | `V::int()->multipleOf(5)` |
| `coerce` | none | none | `V::int()->coerce()` |

A bound that is not finite, `between` with `$min` above `$max`, and a divisor that is zero, negative or not finite throw `InvalidArgumentException`.

## `V::boolean()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::boolean` | none: accepts `true` and `false` | `invalid_type`, `required` | `V::boolean()` |
| `coerce` | none | none | `V::boolean()->coerce()` |

## `V::date()`

Accepts a `DateTimeInterface` and returns a `DateTimeImmutable`. A limit given as a string is read with `new DateTimeImmutable($limit)`, and an int as a Unix timestamp; `format` and `timezone` do not apply to limits.

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::date` | none | `invalid_type`, `invalid_date`, `required` | `V::date()` |
| `format` | `string $format`: the format strings are read with | none | `V::date()->coerce()->format('Y-m-d')` |
| `timezone` | `string\|DateTimeZone $timezone`: the zone strings are read in | none | `V::date()->coerce()->timezone('UTC')` |
| `min` | `DateTimeInterface\|string\|int $min`: inclusive | `too_early` | `V::date()->min('2024-01-01')` |
| `max` | `DateTimeInterface\|string\|int $max`: inclusive | `too_late` | `V::date()->max('2024-12-31')` |
| `after` | `DateTimeInterface\|string\|int $min`: exclusive | `too_early` | `V::date()->after('2024-01-01')` |
| `before` | `DateTimeInterface\|string\|int $max`: exclusive | `too_late` | `V::date()->before('2024-12-31')` |
| `between` | `$min`, `$max`: both inclusive | `out_of_range` | `V::date()->between('2024-01-01', '2024-12-31')` |
| `coerce` | none | none | `V::date()->coerce()` |

With `coerce()`, an impossible date such as `2024-02-30` fails with `invalid_date`; it is not moved to the next month. A limit string that cannot be read throws the exception of `new DateTimeImmutable()`, and an unknown zone name the exception of `new DateTimeZone()`, when the schema is built.

## `V::literal()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::literal` | `string\|int\|float\|bool\|null\|UnitEnum $value` | `invalid_literal`, `required` | `V::literal('admin')` |

The comparison is `===`. `V::literal(null)` accepts `null`. `NAN` throws `InvalidArgumentException`.

## `V::enum()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::enum` | `array $values`: a non-empty list of strings, ints, bools or finite floats | `invalid_enum_value`, `required` | `V::enum(['draft', 'sent'])` |
| `V::enum` | `string $values`: the class name of a backed enum | `invalid_enum_value`, `required` | `V::enum(Status::class)` |

The comparison is strict. With a backed enum, the schema accepts a backing value or a case of that enum, and returns the case. An empty list, a value of another type, and a class that does not exist, is not a backed enum or has no cases throw `InvalidArgumentException`.

## `V::null()` and `V::mixed()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::null` | none: accepts only `null` | `invalid_type` | `V::null()` |
| `V::mixed` | none: accepts any value except `null` | `required` | `V::mixed()` |

## `V::object()`

Accepts an object and returns a `stdClass`. A key counts as present when it is a public, initialized property (`get_object_vars`).

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::object` | `array $shape`: key => schema | `invalid_type`, `required` | `V::object(['name' => V::string()])` |
| `strip` | none: extra keys are dropped (the default) | none | `V::object(['a' => V::int()])->strip()` |
| `strict` | none: each extra key is an issue at its own path | `unrecognized_keys` | `V::object(['a' => V::int()])->strict()` |
| `passthrough` | none: extra keys are copied after the shape fields, in input order | none | `V::object(['a' => V::int()])->passthrough()` |
| `catchall` | `Schema $schema`: parses each extra key | the codes of `$schema` | `V::object(['a' => V::int()])->catchall(V::string())` |
| `pick` | `array $keys` | none | `V::object(['a' => V::int(), 'b' => V::int()])->pick(['a'])` |
| `omit` | `array $keys` | none | `V::object(['a' => V::int(), 'b' => V::int()])->omit(['b'])` |
| `extend` | `array $shape`: fields to add or replace | none | `V::object(['a' => V::int()])->extend(['b' => V::string()])` |
| `merge` | `ObjectSchema $other`: its fields win over equal keys | none | `V::object(['a' => V::int()])->merge(V::object(['b' => V::int()]))` |
| `shape` | `array $shape`: replaces the whole shape | none | `V::object(['a' => V::int()])->shape(['b' => V::int()])` |
| `partial` | none: every field becomes optional | none | `V::object(['a' => V::int()])->partial()` |
| `required` | none: every optional field becomes required | none | `V::object(['a' => V::int()->optional()])->required()` |
| `asArray` | none: the result is an associative array | none | `V::object(['a' => V::int()])->asArray()` |
| `coerce` | none | none | `V::object(['a' => V::int()])->coerce()` |

`strip`, `strict`, `passthrough` and `catchall` exclude each other; the last one called wins.

A shape field is in the result when its key was in the input or when its schema produced a value other than `null`.

A shape value that is not a schema, and an unknown key in `pick` or `omit`, throw `InvalidArgumentException`. `pick`, `omit`, `extend`, `merge`, `shape`, `partial` and `required` throw `LogicException` on a schema that has a `refine` or a `transform`, and `merge` throws it when `$other` has one.

## `V::_array()`

Accepts a list (`array_is_list`).

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::_array` | `?Schema $schema`: the schema of each element; without it, any element passes | `invalid_type`, `required` | `V::_array(V::int())` |
| `of` | `Schema $schema`: replaces the element schema | none | `V::_array()->of(V::int())` |
| `min` | `int $length` | `too_small` | `V::_array(V::int())->min(1)` |
| `max` | `int $length` | `too_big` | `V::_array(V::int())->max(5)` |
| `length` | `int $length` | `invalid_length` | `V::_array(V::int())->length(3)` |
| `nonempty` | none | `too_small` | `V::_array(V::int())->nonempty()` |
| `coerce` | none | none | `V::_array(V::int())->coerce()` |

A negative length throws `InvalidArgumentException`.

## `V::union()`

| Method | Parameters | Issue code | Example |
|---|---|---|---|
| `V::union` | `Schema ...$schemas`: at least two | `invalid_union`, `required`, or the codes of one member | `V::union(V::string(), V::int())` |

Members are tried in order; the first that passes gives the result. When every member fails, the union reports, in this order of preference:

1. for a `null` input, one `required` issue;
2. the issues of the first member that accepted the type and failed a rule or a child;
3. one `invalid_union` issue.

Fewer than two members throws `InvalidArgumentException`.
