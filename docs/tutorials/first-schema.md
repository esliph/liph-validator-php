# Validate your first object

In this tutorial we build the validation of a sign-up form: a name, an email and an optional age. We start with a single string and end with a schema that accepts good data, lists every mistake in bad data and returns a clean object.

## Before we start

You need PHP 8.3 or newer and Composer. In an empty folder, install the library:

```sh
composer require esliph/validator
```

Create a file named `signup.php` with this first line:

```php
require 'vendor/autoload.php';
```

Each step below replaces the rest of the file. Run it with `php signup.php` and check that the output matches the `// prints:` comments.

## 1. Validate a string

A schema describes what a valid value looks like. `V::string()` describes a string, and `parse` checks a value against it.

```php
use Esliph\Validator\V;

$name = V::string()->parse('Ada');

echo $name, "\n"; // prints: Ada
```

`parse` returned the value because it is valid.

## 2. Validate an object

`V::object` takes a map from each key to the schema of its value. This schema describes a user with a `name` and an `email`:

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string(),
  'email' => V::string(),
]);

$user = $schema->parse((object) ['name' => 'Ada', 'email' => 'ada@example.com']);

echo $user->name, "\n"; // prints: Ada
echo $user->email, "\n"; // prints: ada@example.com
```

`parse` returned a new object with the validated fields.

## 3. Add rules

Any string passes so far. We chain rules on each field: `min(2)` asks for at least two characters, and `email()` asks for an email address.

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'email' => V::string()->email(),
]);

$user = $schema->parse((object) ['name' => 'Ada', 'email' => 'ada@example.com']);

echo $user->name, "\n"; // prints: Ada
```

The valid data still passes. Next we send bad data.

## 4. See a failure

We swap `parse` for `safeParse`, which returns a result instead of throwing. The result has a `success` flag and a list of `issues`, and each issue names the field and the problem.

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'email' => V::string()->email(),
]);

$result = $schema->safeParse((object) ['name' => 'A', 'email' => 'ada@example.com']);

echo $result->success ? 'valid' : 'invalid', "\n"; // prints: invalid
echo $result->issues[0]->pathString(), "\n"; // prints: name
echo $result->issues[0]->message, "\n"; // prints: Must be at least 2 characters
```

The name `A` is too short, and the issue says so.

## 5. Add an optional field

Every field is required until we say otherwise. We add an `age` that may be missing, and that must be at least 18 when it is present:

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'email' => V::string()->email(),
  'age' => V::int()->min(18)->optional(),
]);

$without = $schema->parse((object) ['name' => 'Ada', 'email' => 'ada@example.com']);
$with = $schema->parse((object) ['name' => 'Ada', 'email' => 'ada@example.com', 'age' => 36]);

echo property_exists($without, 'age') ? 'has age' : 'no age', "\n"; // prints: no age
echo $with->age, "\n"; // prints: 36
```

Both inputs pass. When `age` is missing from the input, it is missing from the result too.

## 6. Report every error

A real form often has more than one mistake. We go back to `parse` and catch the `ValidatorException` it throws. `getFlatMessages` gives one message per field:

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'email' => V::string()->email(),
  'age' => V::int()->min(18)->optional(),
]);

try {
  $schema->parse((object) ['name' => 'A', 'email' => 'not-an-email']);
} catch (ValidatorException $e) {
  echo json_encode($e->getFlatMessages()), "\n"; // prints: {"name":"Must be at least 2 characters","email":"Invalid email address"}
}
```

Both mistakes came back from a single parse.

## What we built

We built a schema that accepts a valid sign-up, returns a clean object and lists every mistake by field name.

Where to go next:

- Your data comes from `$_POST` or a query string: [How to validate form and query string input](../how-to/validate-form-and-query-input.md).
- You want to show the errors to a user or an API client: [How to handle validation errors](../how-to/handle-validation-errors.md).
- You want every method of every schema: the [schema reference](../reference/schemas.md).
- You want to know what happens inside a parse: [The parse pipeline](../explanation/parse-pipeline.md).
