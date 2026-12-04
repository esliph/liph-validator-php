# How to add an issue code

This guide adds a code for a failure that no existing code describes. Reuse a code whenever one fits: a code names the kind of failure, not the schema ([The error model](../../explanation/error-model.md#codes-name-the-failure-not-the-schema)).

1. Check the codes in use:

   ```sh
   grep -rhoE "(code: |issue\()'[a-z_]+'" src | grep -oE "'[a-z_]+'" | sort -u
   ```

2. If the code belongs to a `Rule`, set it in the rule's `code` argument and stop at step 5. Rule messages are not part of `messages()`.
3. If the schema emits the code itself, create the issue with `$this->issue(...)`, passing the original `$input`. Never construct an `Issue` directly in a schema.
4. Add the code to the `messageCodes()` of the class that emits it, so `messages()` accepts it. In the test class, override `messageProbe` with the code and an input that triggers it; see [Test base classes](../../reference/contributing/test-base-classes.md).
5. Add the code to [Issue codes](../../reference/issue-codes.md) and a line to `CHANGELOG.md`.
6. Run `make test` and `make analyse`. `messages(['<new_code>' => '...'])` now changes the message, and a code the class does not list is still refused.
