# How to handle validation errors

This guide picks how a parse reports a failure and turns the issues into what a form or an API client needs. The classes and methods it uses are in [Results and errors](../reference/results-and-errors.md).

## Choose how the parse reports a failure

- If invalid data is an exceptional case, call `parse` and catch `ValidatorException`.
- If you handle the failure where you parse, call `safeParse` and read `success` and `issues`.
- If you only need a yes or no, call `isValid`.

```php
use Esliph\Validator\V;

$adult = V::int()->min(18);

$result = $adult->safeParse(10);

echo json_encode($result->success), ' ', $result->issues[0]->code, "\n"; // prints: false too_small
echo json_encode($adult->isValid(20)), "\n"; // prints: true
```

## Show one message per form field

Catch the exception and call `getFlatMessages()`. The keys are the dotted paths of the fields.

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'tags' => V::_array(V::string()),
]);

try {
  $schema->parse((object) ['name' => 'A', 'tags' => ['ok', 5]]);
} catch (ValidatorException $e) {
  echo json_encode($e->getFlatMessages()), "\n"; // prints: {"name":"Must be at least 2 characters","tags.1":"Expected string, received int"}
}
```

If a field can fail more than one rule and you want every message, call `getMessagesByPath()` instead.

## Check one field

Call `hasIssueAt()` or `getIssuesAt()` with the dotted path:

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

$schema = V::object(['email' => V::string()->email(), 'name' => V::string()]);

try {
  $schema->parse((object) ['email' => 'x', 'name' => 'Ada']);
} catch (ValidatorException $e) {
  echo json_encode($e->hasIssueAt('email')), ' ', json_encode($e->hasIssueAt('name')), "\n"; // prints: true false
  echo $e->getIssuesAt('email')[0]->code, "\n"; // prints: invalid_format
}
```

## Return the errors from an API

Call `toJson()` for a JSON body, or `toArray()` to build your own. Each entry has the `path` as an array, the `message` and the `code`.

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

$schema = V::object(['email' => V::string()->email()]);

try {
  $schema->parse((object) ['email' => 'x']);
} catch (ValidatorException $e) {
  echo $e->toJson(), "\n"; // prints: [{"path":["email"],"message":"Invalid email address","code":"invalid_format"}]
}
```

## Change a message

For a rule, pass the message as the last argument of the rule method. It can be a string or a closure that receives the value and the parameters of the rule.

```php
use Esliph\Validator\V;

$fixed = V::string()->min(3, 'Too short');
$dynamic = V::string()->min(3, fn($value, array $params): string => "Needs {$params['length']} characters");

echo $fixed->safeParse('ab')->issues[0]->message, "\n"; // prints: Too short
echo $dynamic->safeParse('ab')->issues[0]->message, "\n"; // prints: Needs 3 characters
```

For a failure that no rule produces, such as `required` or `invalid_type`, pass a map from code to message to `messages()`:

```php
use Esliph\Validator\V;

$name = V::string()->messages([
  'required' => 'Name is required',
  'invalid_type' => fn($value): string => 'Name must be text, got ' . get_debug_type($value),
]);

echo $name->safeParse(null)->issues[0]->message, "\n"; // prints: Name is required
echo $name->safeParse(['a'])->issues[0]->message, "\n"; // prints: Name must be text, got array
```

The codes each schema accepts in `messages()` and the parameters each rule passes to a message closure are in the [issue code reference](../reference/issue-codes.md).
