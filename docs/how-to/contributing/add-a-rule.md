# How to add a rule to a schema

This guide adds a new check to an existing schema class, such as a `hasDigit()` method on `StringSchema`. It assumes `make test` passes on your checkout. The conventions it follows are listed in [Schema internals](../../reference/contributing/schema-internals.md#code-conventions).

1. Add a public method to the schema class. It returns `static` and takes the message as its last argument, `string|Closure|null $message = null`.
2. If the method takes arguments, validate them first and throw `InvalidArgumentException` for a bad one.
3. Return `$this->addRule(new Rule(...))` with named arguments, the parameters in `params`, a `static` check closure and a default message string. Reuse an existing code if one fits; the codes are in [Issue codes](../../reference/issue-codes.md).

   ```php
   public function hasDigit(string|Closure|null $message = null): static {
     return $this->addRule(new Rule(
       name: 'hasDigit',
       code: 'invalid_format',
       check: static fn(string $value): bool => preg_match('/\d/', $value) === 1,
       message: $message ?? 'Must contain a digit'
     ));
   }
   ```

4. In the test class of the schema, add three tests: a value that passes, a value that fails with the expected code, and a custom message. Name them as in [Test base classes](../../reference/contributing/test-base-classes.md#test-names).
5. Add a row to [the schema reference](../../reference/schemas.md) and to the rule messages table of [Issue codes](../../reference/issue-codes.md#messages-of-rules).
6. Add a line under `## [Unreleased]` in `CHANGELOG.md`.
7. Run `make test` and `make analyse`. Both pass.

If no existing code describes the failure, also follow [How to add an issue code](add-an-issue-code.md).
