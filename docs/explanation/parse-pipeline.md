# The parse pipeline

Every schema parses a value with the same sequence of steps, and the order of those steps explains most of the library's behavior: why a blank form field counts as missing, why a default is not coerced, why a `refine` on an object never sees a broken field, and why a transform never runs on invalid data. This page walks through the sequence and the reason for each position in it.

## One sequence, three ways to report it

`parse`, `safeParse` and `isValid` run the same sequence, in `Schema::_parse`, starting with an empty path. They differ only in how they hand the outcome back: `safeParse` returns the `ParseResult` as it is, `parse` turns a failure into a `ValidatorException`, and `isValid` keeps only `success`. Choosing one is a choice about control flow, never about what gets validated.

Each schema class changes only the hooks the sequence calls. `Schema` owns the order, so every schema, including one written outside the library, inherits the same guarantees.

## The steps

0. **Coercion.** Only with `coerce()` and a non-`null` value: `coerceInput` converts the value, returns it unchanged when it cannot convert, or returns `null` for a blank string. The original input is kept apart.
1. **Absent value.** For `null`: the default if there is one, else success with `null` under `optional()`, else a `required` issue. A few classes (`V::null()`, `V::union()`, `V::literal(null)`) let `null` go on to step 2 instead.
2. **Type check.** `parseType` checks the type only. A failure here ends the parse.
3. **Children and normalizers.** `validateType` runs work that needs the right type but comes before the rules: an object parses its fields and applies its unknown-key mode, an array parses its elements, a string applies `trim` and the case changes.
4. **Rules.** Every `Rule` runs over the output of step 3, and every failure is collected.
5. **Transforms.** The transforms run in order, on success only.

## Why this order

**Coercion comes before the check for `null`.** A form sends `''` for a field left empty. Coercion turns a blank string into `null`, and from then on one rule decides what an absent value means: the default, `optional()` or `required`. If the check for `null` came first, a blank field would reach the type check and fail as `invalid_type`, and the caller would need a second mechanism to say "empty means missing".

**The default comes after coercion and is not coerced.** The default replaces the input, so an issue it causes quotes the default and not the `null` the caller sent. The price is that, under `coerce()`, a default must already have the output type. A default written as raw input fails:

```php
use Esliph\Validator\V;

$count = V::int()->coerce()->_default('5')->safeParse(null);

echo $count->issues[0]->message, "\n"; // prints: Expected int, received string
echo V::int()->coerce()->_default(5)->parse(null), "\n"; // prints: 5
```

The same holds for dates and objects, whose defaults would otherwise be strings and arrays.

**The type check short-circuits.** Steps 3 to 5 assume the type: rule closures are typed for it, and children are read with `get_object_vars` or `foreach`. On a value of the wrong type they would produce noise at best and a `TypeError` at worst, so a wrong type returns its one issue and nothing else.

**Rules run only after every child passed.** A `refine` on an object reads its fields. If a field had failed, the rule would read a value already declared invalid, and its issue would report the same problem a second time, in words that point somewhere else. So the rules see the cleaned output of step 3: the normalized string, or the object with the unknown keys already handled.

**Rules collect every issue.** A caller who shows the errors of a form needs all of them at once, not one per round trip. The cost is that every rule runs even after one failed.

**Transforms run last.** A transform may change the type or the shape of the value, and the rules are written for the type the schema validates. Before the rules, a transform would hand them a value they were not written for; after a failure, it would work on a value about to be rejected.

## Paths

A composite schema parses each child with the path extended by the field key or the list index. The child's issues carry that path, so an error inside a list of objects reads `['items', 0, 'name']`, and `pathString()` gives `items.0.name`. The parent never rewrites the issues of its children.

## Plain and dirty failures

A failure at step 2 means the schema did not recognize the type. A failure at step 3 or 4 means it recognized the type and the value failed a rule or a child; such a result is marked `dirty`. The flag is internal, and its only reader is `V::union()`, which uses it to report the member that came closest to accepting the value. [Design decisions](design-decisions.md#a-union-reports-one-failure-not-all-of-them) explains that choice.

## Related pages

- The hooks each class implements: [The schema hierarchy](schema-hierarchy.md).
- How issues and messages are built: [The error model](error-model.md).
- What each step accepts and produces, method by method: the [schema reference](../reference/schemas.md).
