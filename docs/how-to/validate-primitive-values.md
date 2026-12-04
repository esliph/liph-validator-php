# How to validate primitive values

This guide covers strings, numbers, booleans, dates, fixed values, sets of values, `null` and values of any type. Every method and its issue code is in the [schema reference](../reference/schemas.md).

## Check the length of a string

Use `min`, `max` or `length`. `nonempty()` is the same as `min(1)`.

```php
use Esliph\Validator\V;

$schema = V::string()->min(3)->max(10);

echo json_encode($schema->isValid('abcd')), "\n"; // prints: true
echo json_encode($schema->isValid('ab')), "\n"; // prints: false
```

## Check the format of a string

Use `email`, `url`, `uuid` or `regex`. To check a part of the string, use `startsWith`, `endsWith` or `includes`.

```php
use Esliph\Validator\V;

$email = V::string()->email();
$uuid = V::string()->uuid();
$slug = V::string()->regex('/^[a-z0-9-]+$/');

echo json_encode($email->isValid('ada@example.com')), "\n"; // prints: true
echo json_encode($uuid->isValid('123e4567-e89b-12d3-a456-426614174000')), "\n"; // prints: true
echo json_encode($slug->isValid('Not A Slug')), "\n"; // prints: false
```

## Clean a string before checking it

Chain `trim`, `toLowerCase` or `toUpperCase` before the rules. The rules see the cleaned string, and the result is the cleaned string.

```php
use Esliph\Validator\V;

$schema = V::string()->trim()->toLowerCase()->email();

echo $schema->parse('  Ada@Example.COM '), "\n"; // prints: ada@example.com
```

## Validate a number

Use `V::int()` for whole numbers, `V::float()` for decimals and `V::number()` for either. Limit the value with `min`, `max`, `between`, `positive` and the other methods in the [reference](../reference/schemas.md#vint-vfloat-and-vnumber).

```php
use Esliph\Validator\V;

$quantity = V::int()->between(1, 10)->multipleOf(5);

echo json_encode($quantity->isValid(5)), "\n"; // prints: true
echo json_encode($quantity->isValid(7)), "\n"; // prints: false
echo $quantity->safeParse(15)->issues[0]->code, "\n"; // prints: too_big
```

To reject decimals, use `V::int()`. It rejects `1.5` instead of rounding it.

```php
use Esliph\Validator\V;

echo V::int()->safeParse(1.5)->issues[0]->message, "\n"; // prints: Expected int, received float
```

## Validate a boolean

Use `V::boolean()`. If the value arrives as the text `'true'` or `'false'`, add `coerce()`.

```php
use Esliph\Validator\V;

echo json_encode(V::boolean()->isValid('true')), "\n"; // prints: false
echo json_encode(V::boolean()->coerce()->parse('true')), "\n"; // prints: true
```

## Validate a date

Use `V::date()`. It accepts a `DateTimeInterface` and returns a `DateTimeImmutable`. `min` and `max` include the limit; `after` and `before` exclude it.

```php
use Esliph\Validator\V;

$schema = V::date()->min('2024-01-01');

echo $schema->parse(new DateTimeImmutable('2024-03-01'))->format('Y-m-d'), "\n"; // prints: 2024-03-01
echo $schema->safeParse(new DateTimeImmutable('2023-12-31'))->issues[0]->code, "\n"; // prints: too_early
```

If the date arrives as a string or a timestamp, add `coerce()`. To read a fixed format or time zone, add `format` and `timezone`.

```php
use Esliph\Validator\V;

$schema = V::date()->coerce()->format('d/m/Y')->timezone('UTC');

echo $schema->parse('01/03/2024')->format('Y-m-d'), "\n"; // prints: 2024-03-01
echo $schema->safeParse('not a date')->issues[0]->code, "\n"; // prints: invalid_date
```

## Accept only one value

Use `V::literal`. The comparison is strict (`===`).

```php
use Esliph\Validator\V;

$schema = V::literal('admin');

echo $schema->parse('admin'), "\n"; // prints: admin
echo $schema->safeParse('user')->issues[0]->code, "\n"; // prints: invalid_literal
```

## Accept a value from a set

Pass a list of values to `V::enum`. To get an enum case back, pass the name of a backed enum instead.

```php
use Esliph\Validator\V;

enum Status: string {
  case Draft = 'draft';
  case Sent = 'sent';
}

echo V::enum(['draft', 'sent'])->parse('draft'), "\n"; // prints: draft
echo V::enum(Status::class)->parse('sent')->name, "\n"; // prints: Sent
echo V::enum(Status::class)->safeParse('lost')->issues[0]->code, "\n"; // prints: invalid_enum_value
```

## Accept `null` or any value

Use `V::null()` for a value that must be `null`, and `V::mixed()` for a value of any type. `V::mixed()` treats `null` as missing; add `optional()` to accept it.

```php
use Esliph\Validator\V;

echo json_encode(V::null()->isValid(null)), "\n"; // prints: true
echo json_encode(V::mixed()->isValid([1, 2])), "\n"; // prints: true
echo json_encode(V::mixed()->isValid(null)), "\n"; // prints: false
echo json_encode(V::mixed()->optional()->isValid(null)), "\n"; // prints: true
```
