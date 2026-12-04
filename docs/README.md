# esliph/validator documentation

The documentation is split by what you need right now: learning the library, getting a task done, looking up a fact, or understanding why it works the way it does. Each section has pages for people who use the library and, where they need it, for people who change it.

## Tutorial

New to the library? Start with [Validate your first object](tutorials/first-schema.md). You build a sign-up form validator, from a single string to an object that reports every mistake.

## How-to guides

Recipes for a task you already have in mind.

Using the library:

- [How to validate primitive values](how-to/validate-primitive-values.md): strings, numbers, booleans, dates, fixed values and enums.
- [How to validate objects, arrays and unions](how-to/validate-objects-arrays-and-unions.md): extra keys, optional fields, lists and alternatives.
- [How to derive an object schema](how-to/derive-object-schemas.md): `pick`, `omit`, `extend`, `merge`, `partial`.
- [How to validate form, query string and JSON input](how-to/validate-form-and-query-input.md): text input with `coerce()`, blank fields and defaults.
- [How to add rules, transforms and defaults](how-to/add-rules-transforms-and-defaults.md): `refine`, cross-field checks, `transform`, `_default`, `apply`.
- [How to handle validation errors](how-to/handle-validation-errors.md): `parse` or `safeParse`, messages per field, API responses, custom messages.

Changing the library:

- [How to add a rule to a schema](how-to/contributing/add-a-rule.md)
- [How to add an issue code](how-to/contributing/add-an-issue-code.md)
- [How to create a schema](how-to/contributing/create-a-schema.md)
- [How to compare benchmarks with another commit](how-to/contributing/compare-benchmarks.md)

Branches, commit format and the checks a pull request needs are in [CONTRIBUTING.md](../CONTRIBUTING.md).

## Reference

Facts to look up while you work.

- [Schemas](reference/schemas.md): every factory of `V`, every method, its parameters and issue codes, and what `coerce()` converts.
- [Issue codes](reference/issue-codes.md): every code, every default message, the parameters of message closures, and the codes `messages()` accepts.
- [Results and errors](reference/results-and-errors.md): `ParseResult`, `Issue`, `ValidatorException`, and the exceptions a schema throws when it is built.

For contributors:

- [Source layout](reference/contributing/source-layout.md): namespaces, folders and the class behind each factory.
- [Schema internals](reference/contributing/schema-internals.md): the hooks and helpers of a schema class, `Rule`, `ParseResult` constructors, code conventions.
- [Test base classes](reference/contributing/test-base-classes.md): which base a test class extends and what it requires.
- [Tooling](reference/contributing/tooling.md): every `make` target, PHPStan, PHPUnit and PHPBench.

## Explanation

Background that makes the behavior predictable.

- [The parse pipeline](explanation/parse-pipeline.md): the steps of every parse and why they come in that order.
- [Design decisions and their costs](explanation/design-decisions.md): immutable schemas, the union report, `strip` by default, collecting every issue.
- [The error model](explanation/error-model.md): issues versus exceptions, schema issues versus rules, and how messages are chosen.
- [The schema hierarchy](explanation/schema-hierarchy.md): why the class tree has its levels, and the behavior that follows from them.
