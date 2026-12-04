# How to validate form, query string and JSON input

A form (`$_POST`) or a query string (`$_GET`) arrives as an associative array of strings, and a request body as JSON text. This guide turns that input into typed values with `coerce()`. Which schemas have `coerce()` and what each one converts is in the [schema reference](../reference/schemas.md#coercion).

## Validate a form

Call `coerce()` on the object schema, so that it accepts an associative array. Call it also on every field that is not a string, so that the field reads its text.

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string()->min(2),
  'age' => V::int()->coerce(),
  'newsletter' => V::boolean()->coerce(),
])->coerce();

$user = $schema->parse(['name' => 'Ada', 'age' => '36', 'newsletter' => 'true']);

echo $user->age + 1, "\n"; // prints: 37
echo json_encode($user->newsletter), "\n"; // prints: true
```

## Handle a field the user left blank

A browser sends `''` for an empty field. With `coerce()`, a blank string counts as missing on every schema except `V::string()`. Choose what a blank field means:

- To accept it as `null`, add `optional()`.
- To replace it, add `_default(...)` with a value of the final type.
- To reject it, add neither: it fails with `required`.

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string(),
  'age' => V::int()->coerce()->optional(),
  'seats' => V::int()->coerce()->_default(1),
  'zip' => V::int()->coerce(),
])->coerce();

$result = $schema->safeParse(['name' => 'Ada', 'age' => '', 'seats' => '', 'zip' => '']);

echo $result->issues[0]->pathString(), ' ', $result->issues[0]->code, "\n"; // prints: zip required
echo json_encode($schema->parse(['name' => 'Ada', 'age' => '', 'seats' => '', 'zip' => '01001'])), "\n"; // prints: {"name":"Ada","age":null,"seats":1,"zip":1001}
```

To reject a blank string field, add `min(1)` or `nonempty()` to `V::string()`.

## Validate a query string

Use the same schema shape as a form. Give each optional parameter a default of the final type:

```php
use Esliph\Validator\V;

$schema = V::object([
  'page' => V::int()->coerce()->min(1)->_default(1),
  'active' => V::boolean()->coerce()->optional(),
])->coerce();

$query = $schema->parse(['active' => 'false']);

echo $query->page, "\n"; // prints: 1
echo json_encode($query->active), "\n"; // prints: false
echo $schema->safeParse(['page' => 'abc'])->issues[0]->code, "\n"; // prints: invalid_type
```

A default is not converted. `_default('1')` on `V::int()->coerce()` fails with `invalid_type`; write `_default(1)`.

## Validate a JSON body

Call `coerce()` on the object or array schema, and pass the JSON text. The fields keep their JSON types, so they need no `coerce()` of their own.

```php
use Esliph\Validator\V;

$schema = V::object([
  'name' => V::string(),
  'tags' => V::_array(V::string()),
])->coerce();

$data = $schema->parse('{"name": "Ada", "tags": ["math", "code"]}');

echo $data->name, ' ', count($data->tags), "\n"; // prints: Ada 2
echo $schema->safeParse('{not json')->issues[0]->code, "\n"; // prints: invalid_type
```

To get an associative array instead of an object, add `asArray()`.
