# The schema hierarchy

The schema classes form a small tree. `Schema` owns the pipeline, and each subclass supplies the type check and, where needed, the hooks around it. This page explains why the tree has the levels it has and which behavior follows from where a class sits. The tree itself, the hooks and their contracts are listed in [Schema internals](../reference/contributing/schema-internals.md); the order in which the hooks run is in [The parse pipeline](parse-pipeline.md).

## Coercion is a level, not a flag

The `coerce` flag lives in `Schema`, but only `CoercibleSchema` exposes `coerce()`. A union, an enum, a literal, `V::null()` and `V::mixed()` have no meaningful conversion: a union would not know which member's conversion to apply, and an enum or a literal already compares against exact values. Putting `coerce()` on a level of its own means these classes have no method to call, instead of a method that silently does nothing.

The contract of `coerceInput` follows from its place before every other step. It never throws and never creates an issue: a value it cannot convert is passed on unchanged, and the type check reports it with the original value in the message. That keeps one place, the type check, responsible for saying "wrong type", whether or not coercion ran.

## A blank string is absent, except for strings

Every coercible schema except `StringSchema` turns a blank string into `null`, so a form field left empty means "missing" to a number, a boolean, a date, an object or an array. For a string schema, `''` is a perfectly good string; treating it as missing would make it impossible to accept an empty text field without a default. Rejecting empty text is the job of `min(1)` or `nonempty()`.

## Numbers share one base

`IntegerSchema` and `FloatSchema` extend `NumberSchema`, which owns every numeric rule, the coercion of numeric strings and the `not_finite` check. The subclasses only narrow which values pass the type check. A numeric rule therefore behaves the same on all three, and a fix to one fixes all.

## Normalizers are not rules

`trim()`, `toLowerCase()` and `toUpperCase()` change the string; they cannot fail. They run in step 3, before the rules, so a rule and its message see the cleaned value. They are not transforms either: a transform runs after the rules and may change the type, while a normalizer runs before them and keeps the value a string. A default goes through the same pipeline, so it is normalized too.

On invalid UTF-8 the case normalizers leave the string intact rather than let the multibyte functions replace the bad bytes. The length rules and the case rules then fail on their own, and a plain `V::string()` accepts the string as it is.

## What counts as a key of an object

`ObjectSchema` reads an object with `get_object_vars`. Only public, initialized properties count. A property served by `__get` is not read, an uninitialized typed property counts as missing, and the entries of a `Traversable` such as `ArrayObject` are neither fields nor unknown keys, so `strict()` does not reject them. The rule is the one PHP already uses for "the visible state of an object", which keeps the schema from guessing.

A field enters the result when its key existed in the input, or when its schema produced a non-`null` value. An optional field that was absent stays absent instead of appearing as `null`. That keeps the result faithful to the input, at the price that a `refine` or `transform` on the object must read optional fields with `??`.

## The union delegates `null`

`UnionSchema` lets `null` through to its members instead of answering `required` itself. Whether `null` is acceptable is a property of a member (`optional()`, a default, `V::null()`), so the members decide. Which failure the union reports when they all reject the value is explained in [Design decisions](design-decisions.md#a-union-reports-one-failure-not-all-of-them).

## Related pages

- How the issues of each class are built: [The error model](error-model.md).
- How to add a class to the tree: [How to create a schema](../how-to/contributing/create-a-schema.md).
