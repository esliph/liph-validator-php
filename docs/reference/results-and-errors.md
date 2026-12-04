# Results and errors

The values a parse returns or throws, and the exceptions a schema throws when it is built.

## Parse methods

| Method | Returns | On invalid data |
|---|---|---|
| `Schema::parse(mixed $value)` | the validated value | throws `ValidatorException` |
| `Schema::safeParse(mixed $value)` | `ParseResult` | returns a `ParseResult` with `success` false |
| `Schema::isValid(mixed $value)` | `bool` | returns `false` |

None of them catches an exception thrown by a closure you passed to the schema (`refine`, `transform`, a `_default` closure, a message closure) or by the `__toString` of a `Stringable` that `V::string()->coerce()` converts. Such an exception leaves the call unchanged.

## `Esliph\Validator\Results\ParseResult`

Readonly, final. Returned by `safeParse`.

| Property | Type | Value |
|---|---|---|
| `success` | `bool` | `true` when the value is valid |
| `data` | `mixed` | the validated value; `null` on failure |
| `issues` | `Issue[]` | every issue, in the order they were found; empty on success |

`ParseResult::ok`, `fail`, `fails` and `dirty`, and the `dirty` property, exist for schema classes; see [Schema internals](contributing/schema-internals.md).

## `Esliph\Validator\Errors\Issue`

Readonly, final.

| Member | Type | Value |
|---|---|---|
| `path` | `array` | the keys and list indexes from the root to the failing value; `[]` at the root |
| `message` | `string` | the resolved message |
| `code` | `string` | one of the [issue codes](issue-codes.md) |
| `pathString()` | `string` | `path` joined with `.`; `''` at the root |

## `Esliph\Validator\Errors\ValidatorException`

Final, extends `RuntimeException`. Thrown by `parse`. Methods that take a `$path` expect the `pathString()` form, such as `'users.0.email'`.

| Method | Returns |
|---|---|
| `getIssues()` | `Issue[]`: every issue |
| `getFirstIssue()` | `?Issue`: the first issue |
| `getIssuesByPath()` | `array<string, Issue[]>`: the issues grouped by `pathString()` |
| `getIssuesAt(string $path)` | `Issue[]`: the issues at one path; `[]` when there is none |
| `hasIssueAt(string $path)` | `bool` |
| `getMessagesByPath()` | `array<string, string[]>`: every message, grouped by `pathString()` |
| `getFlatMessages()` | `array<string, string>`: the first message of each path |
| `toArray()` | `list<array{path: array, message: string, code: string}>` |
| `toJson()` | `string`: `toArray()` as JSON, with Unicode unescaped; throws `JsonException` when encoding fails |

`getMessage()` returns `Validation failed: ` followed by one `[<path>] <message> (code: <code>)` entry per issue, joined with ` | `. The root path is written `(root)`.

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

try {
  V::object(['age' => V::int()])->parse((object) ['age' => 'x']);
} catch (ValidatorException $e) {
  echo $e->getMessage(), "\n"; // prints: Validation failed: [age] Expected int, received string (code: invalid_type)
}
```

## Exceptions when a schema is built

A wrong argument fails when the schema is built, not when it parses.

| Exception | Thrown by |
|---|---|
| `InvalidArgumentException` | a negative length; an invalid regex; a non-finite number bound; number `between` with `$min > $max`; a `multipleOf` divisor that is not a finite number above 0; `V::literal(NAN)`; an invalid `V::enum()` argument; a shape value that is not a schema; an unknown key in `pick` or `omit`; a union with fewer than two members; an unknown code or a value that is not a string or `Closure` in `messages()` |
| `LogicException` | `pick`, `omit`, `extend`, `merge`, `shape`, `partial` or `required` on an object schema that has `refine` or `transform`; `merge` with an object schema that has one |
| PHP date exceptions | a date limit string that `new DateTimeImmutable()` cannot read; a zone name that `new DateTimeZone()` does not know |
