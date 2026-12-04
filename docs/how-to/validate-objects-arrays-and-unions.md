# How to validate objects, arrays and unions

This guide covers keys that are not in the shape, optional fields, lists and values that may take one of several shapes. To build one object schema from another, see [How to derive an object schema](derive-object-schemas.md). Every method is in the [schema reference](../reference/schemas.md).

## Drop, reject or keep extra keys

By default an object schema drops the keys that are not in its shape. To change that, call one of these methods:

- `strict()` reports each extra key as an `unrecognized_keys` issue.
- `passthrough()` copies the extra keys to the result, after the declared fields.
- `catchall($schema)` validates each extra key with `$schema`.

```php
use Esliph\Validator\V;

$shape = ['name' => V::string()];
$input = (object) ['name' => 'Ada', 'role' => 'admin'];

echo json_encode(V::object($shape)->parse($input)), "\n"; // prints: {"name":"Ada"}
echo V::object($shape)->strict()->safeParse($input)->issues[0]->pathString(), "\n"; // prints: role
echo json_encode(V::object($shape)->passthrough()->parse($input)), "\n"; // prints: {"name":"Ada","role":"admin"}
echo json_encode(V::object($shape)->catchall(V::int())->isValid($input)), "\n"; // prints: false
```

If you call more than one of them, the last call wins.

## Read an optional field in `refine` or `transform`

An optional field that is missing from the input is missing from the result. In a `refine` or `transform` on the object, read it with `??`:

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string(),
  'nickname' => V::string()->optional(),
])->transform(fn($user) => $user->nickname ?? $user->name);

echo $schema->parse((object) ['name' => 'Ada']), "\n"; // prints: Ada
echo $schema->parse((object) ['name' => 'Ada', 'nickname' => 'Countess']), "\n"; // prints: Countess
```

## Get an array instead of an object

Add `asArray()` to the object schema:

```php
use Esliph\Validator\V;

$user = V::object(['name' => V::string()])->asArray()->parse((object) ['name' => 'Ada']);

echo $user['name'], "\n"; // prints: Ada
```

## Validate a list

Pass the schema of each element to `V::_array`. Limit the number of elements with `min`, `max`, `length` or `nonempty`. The path of an issue holds the position of the failing element.

```php
use Esliph\Validator\V;

$schema = V::object(['tags' => V::_array(V::string())->min(1)]);

$result = $schema->safeParse((object) ['tags' => ['php', 5]]);

echo $result->issues[0]->pathString(), "\n"; // prints: tags.1
echo $result->issues[0]->message, "\n"; // prints: Expected string, received int
```

`V::_array` accepts a list only. An associative array fails with `invalid_type`.

## Accept one of several schemas

Pass two or more schemas to `V::union`. The first one that accepts the value wins, so list the most specific schemas first.

```php
use Esliph\Validator\V;

$id = V::union(V::string(), V::int());

echo json_encode($id->parse(5)), "\n"; // prints: 5
echo $id->safeParse(true)->issues[0]->code, "\n"; // prints: invalid_union
```

If the members are object schemas, put the one with the most fields first. A smaller object placed first accepts the input and drops the fields it does not know:

```php
use Esliph\Validator\V;

$small = V::object(['id' => V::int()]);
$large = V::object(['id' => V::int(), 'name' => V::string()]);

$input = (object) ['id' => 1, 'name' => 'Ada'];

echo json_encode(V::union($small, $large)->parse($input)), "\n"; // prints: {"id":1}
echo json_encode(V::union($large, $small)->parse($input)), "\n"; // prints: {"id":1,"name":"Ada"}
```

When every member fails, the union reports one member's issues or a single `invalid_union`. [Design decisions](../explanation/design-decisions.md#a-union-reports-one-failure-not-all-of-them) explains which.
