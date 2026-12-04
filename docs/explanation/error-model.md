# The error model

Every failure the library reports is an `Issue`: a path, a message and a code. This page is about why issues are built the way they are: why there are two kinds of failure, why every schema issue passes through one method, and why a mistake in a schema definition throws at once instead of becoming an issue. It is written for contributors, but it also explains behavior a user meets. The signatures it mentions are in [Schema internals](../reference/contributing/schema-internals.md).

## Two kinds of failure, two channels

A failure of the **data** is an issue. It is expected, it is collected with every other failure of the same parse, and it reaches the caller as a list they can show to a user.

A failure of the **code** is an exception. A negative length, an invalid regex, a code that `messages()` does not know, a union of one member: these are mistakes in how the schema was written, and they throw `InvalidArgumentException` or `LogicException` when the schema is built. The library never turns such a mistake into a rule that always fails, because that would hide it until some value happened to reach it, possibly in production.

The same line explains why an exception thrown inside a `refine`, a `transform`, a default closure or a message closure propagates untouched. That code belongs to the caller, and an exception from it is a bug, not a property of the data. Catching it and reporting it as an issue would make a crash look like a validation failure.

## Issues from the schema and issues from rules

There are two sources of issues, and they are kept apart on purpose.

A **rule** is something the user adds: `min`, `email`, `refine`. Its message travels with it, as the last argument of the method that adds it. The default text is built when the rule is created, not when it fails, so the success path of a parse never builds a message, and a failure pays only for the message of the rule that failed. The parameters of the rule are stored beside its check, not captured in a closure, so the check and a message closure receive exactly the same data.

A **schema issue** is something the schema reports on its own: a missing value, a wrong type, an unknown key, a value outside an enum. The user did not add it, so there is no method call to attach a message to. `messages()` fills that gap, as a map from code to message.

Every schema issue goes through one method, `Schema::issue`. That single gate is what makes `messages()` work for every code of every class without each class remembering to look the map up, and it keeps `path` and `code` in the same shape everywhere. `messages()` also checks its keys against the codes the class can actually emit, so a typo fails when the schema is built instead of silently never applying.

## Messages quote what the caller sent

A schema issue receives the original input, before coercion. When `V::int()->coerce()` rejects `'abc'`, the message closure receives `'abc'`, which is what the user typed and what an error message should talk about. Rules are different: they run after coercion and normalization, so their messages see the value the rule checked. A message closure on `min` after `trim()` receives the trimmed string, because that is the string that failed.

## One vocabulary for types

A wrong type reads `Expected int, received string`. Both sides use the names `get_debug_type()` returns (`int`, `float`, `bool`, `null`, a class name), so the expected and received types can be compared by eye and the text never depends on which schema produced it. A few cases name what the type alone would hide, such as `received associative array` for an array schema given a map.

## Codes name the failure, not the schema

A code is a free string, not an enum, so a new schema can add one without changing a central list. To keep the set small, a code names the kind of failure: `too_small` serves the minimum of a string, of a number and of an array. A caller who maps codes to translations or UI states therefore handles one code per idea, whatever schema produced it.

## Related pages

- When in the parse each kind of issue appears: [The parse pipeline](parse-pipeline.md).
- How a union picks the issues it reports: [Design decisions](design-decisions.md#a-union-reports-one-failure-not-all-of-them).
- Every code and default message: [Issue codes](../reference/issue-codes.md).
