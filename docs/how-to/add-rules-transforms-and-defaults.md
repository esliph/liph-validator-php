# How to add rules, transforms and defaults

This guide adds checks the library does not have, changes a value after it passes, and fills a missing value. The built-in rules are in the [schema reference](../reference/schemas.md).

## Add your own rule

Pass a function to `refine`. It receives the value and returns a truthy value when the value is valid. Pass the message as the second argument.

```php
use Esliph\Validator\V;

$even = V::int()->refine(fn(int $n): bool => $n % 2 === 0, 'Must be even');

$result = $even->safeParse(3);

echo $result->issues[0]->message, "\n"; // prints: Must be even
echo $result->issues[0]->code, "\n"; // prints: custom
```

A schema can have several `refine` calls. A parse runs all of them and reports every failure.

## Check two fields against each other

Call `refine` on the object schema. Its function receives the whole object, and runs only after every field passed. The issue has the path of the object, not of a field.

```php
use Esliph\Validator\V;

$signup = V::object([
  'password' => V::string()->min(8),
  'confirm' => V::string(),
])->refine(fn($form) => $form->password === $form->confirm, 'Passwords do not match');

echo $signup->safeParse((object) ['password' => 'secret123', 'confirm' => 'other'])->issues[0]->message, "\n"; // prints: Passwords do not match
```

## Change the value after it passes

Pass a function to `transform`. It receives the valid value and returns the new one. It runs only when every check passed.

```php
use Esliph\Validator\V;

$schema = V::string()->min(2)->transform(fn(string $s): string => strtoupper($s));

echo $schema->parse('ada'), "\n"; // prints: ADA
echo json_encode($schema->isValid('a')), "\n"; // prints: false
```

## Fill a missing value

Pass the value to `_default`. A missing value is `null` or, in an object, an absent key.

```php
use Esliph\Validator\V;

$schema = V::object(['role' => V::string()->_default('member')]);

echo json_encode($schema->parse((object) [])), "\n"; // prints: {"role":"member"}
```

If each result needs a fresh value, such as the current time, pass a closure. The library calls it on every parse.

```php
use Esliph\Validator\V;

$schema = V::object(['createdAt' => V::date()->_default(fn() => new DateTimeImmutable('2024-01-15'))]);

echo $schema->parse((object) [])->createdAt->format('Y-m-d'), "\n"; // prints: 2024-01-15
```

The default must already have the type the schema returns: it is not converted by `coerce()`.

## Reuse a group of rules

Write a function that takes a schema and returns it with the rules, and pass it to `apply`:

```php
use Esliph\Validator\Schemas\Primitive\StringSchema;
use Esliph\Validator\V;

$username = fn(StringSchema $schema): StringSchema => $schema->trim()->min(3)->max(20)->regex('/^[a-z0-9_]+$/');

$login = V::string()->apply($username);

echo $login->parse('  ada_l '), "\n"; // prints: ada_l
```
