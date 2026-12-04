# Schema internals

The protected API a schema class implements and calls, the `Rule` and `ParseResult` constructors, and the code conventions of `src/`. Why it is shaped this way is in [The schema hierarchy](../../explanation/schema-hierarchy.md) and [The error model](../../explanation/error-model.md).

## Class tree

```text
Schema (abstract)
├── CoercibleSchema (abstract): adds coerce()
│   ├── NumberSchema
│   │   ├── IntegerSchema
│   │   └── FloatSchema
│   ├── StringSchema
│   ├── BooleanSchema
│   ├── DateSchema
│   ├── ObjectSchema
│   └── ArraySchema
├── UnionSchema
├── MixedSchema
├── NullSchema
├── LiteralSchema
└── EnumSchema
```

## Hooks of `Schema`

`Schema::_parse(mixed $value, array $path = []): ParseResult` runs the hooks in this order. Only `parseType` is abstract.

| Hook | Default | Contract |
|---|---|---|
| `coerceInput(mixed $value): mixed` | returns `$value` | called only with `coerce()` on and a non-`null` value; returns the converted value, `null` for a blank field, or `$value` unchanged; never throws, never creates an issue |
| `acceptsNull(): bool` | `false` | `true` sends `null` on to `parseType` instead of answering `required` |
| `parseType(mixed $value, array $path, mixed $input): ParseResult` | abstract | checks the type only; `$input` is the value before coercion and goes to every issue |
| `validateType(mixed $value, array $path = []): ParseResult` | returns `ParseResult::ok($value)` | parses children or normalizes; runs only after `parseType` succeeded; its output is what the rules see |
| `validateRules(mixed $value, array $path = []): array` | runs every `Rule` | returns the `Issue[]` of the rules that failed |
| `applyTransforms(mixed $value): mixed` | runs every transform in order | called only on success |

## Helpers of `Schema`

| Method | Use |
|---|---|
| `issue(string $code, string $default, mixed $value, array $path, array $params = []): Issue` | creates every schema issue; applies the `messages()` map; `$value` is the original input |
| `typeIssue(string $expected, mixed $input, array $path, ?string $receivedText = null): Issue` | creates `invalid_type` as `Expected <expected>, received <get_debug_type($input)>`; `$receivedText` replaces the received side |
| `addRule(Rule $rule): static` | returns a clone with the rule appended |
| `messageCodes(): array` (static) | the codes `messages()` accepts for the class; a subclass extends the parent's list with the codes it emits |
| `formatValue(mixed $value): string` (static) | an enum case as `<Enum>::<Case>`, anything else with `var_export` |
| `assertCount(int $n, string $method): void` (static) | throws `InvalidArgumentException` for a negative length |
| `isAssociativeArray(array $array): bool` | `true` for a non-empty array that is not a list |

## Helpers of `CoercibleSchema`

| Method | Use |
|---|---|
| `coerce(): static` | public; returns a clone with coercion on |
| `isBlank(mixed $value): bool` (static) | `true` for a string that is empty after `trim` |
| `decodeJson(string $value, string $opening): mixed` (static) | decodes the trimmed string when it starts with `$opening` (`{` or `[`); JSON objects become `stdClass`; returns `$value` when the text does not start with `$opening` or is invalid JSON |

## `Esliph\Validator\Validation\Rule`

Readonly, final.

| Property | Type | Value |
|---|---|---|
| `name` | `string` | the method name, such as `min` |
| `code` | `string` | the issue code on failure |
| `check` | `Closure(mixed $value, array $params): bool` | returns `true` when the value passes |
| `message` | `string\|Closure(mixed $value, array $params): string\|null` | `null` resolves to `''` |
| `params` | `array` | passed to `check` and to a message closure |

## `ParseResult` constructors

The constructor is private.

| Constructor | Result |
|---|---|
| `ParseResult::ok(mixed $data = null)` | success with `$data` |
| `ParseResult::fail(Issue $issue)` | failure with one issue |
| `ParseResult::fails(array $issues)` | failure with a list of issues |
| `ParseResult::dirty(array $issues)` | `@internal`; failure after the type check, with `dirty` set to `true` |

`_parse` turns a failure of `validateType` or of the rules into a `dirty` result. `UnionSchema` is the only reader of `dirty`.

## Code conventions

- Two-space indentation; the opening brace on the same line.
- A blank line after the opening line of a class.
- `#[Override]` on every overridden method.
- Named arguments for the constructors of `Issue` and `Rule`.
- A `Rule` check closure is `static` and reads its parameters from `$params`.
- A default rule message is a string built when the rule is created; a `Closure` only when the text depends on the checked value.
- A wrong argument throws `InvalidArgumentException` (wrong value) or `LogicException` (wrong state) in the method that receives it.
- Composite schemas append child issues with `array_push`, not `array_merge`.
- Commit messages follow `type: Description`, in English; the types are in [CONTRIBUTING.md](../../../CONTRIBUTING.md).
