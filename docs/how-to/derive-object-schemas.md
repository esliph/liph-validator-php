# How to derive an object schema

This guide builds a new object schema from an existing one, so that a login form, a patch request and a full record share one definition. The original schema never changes.

## Choose the methods

| To | Call |
|---|---|
| keep only some fields | `pick(['a', 'b'])` |
| drop some fields | `omit(['a'])` |
| add or replace fields | `extend(['c' => V::int()])` |
| add the fields of another object schema | `merge($other)` |
| make every field optional | `partial()` |
| make every optional field required | `required()` |
| replace the whole shape | `shape([...])` |

```php
use Esliph\Validator\V;

$user = V::object([
  'name' => V::string(),
  'email' => V::string()->email(),
]);

$login = $user->pick(['email'])->extend(['password' => V::string()->min(8)]);
$patch = $user->partial();

echo json_encode($login->parse((object) ['email' => 'ada@example.com', 'password' => 'secret123'])), "\n"; // prints: {"email":"ada@example.com","password":"secret123"}
echo json_encode($patch->isValid((object) [])), "\n"; // prints: true
echo json_encode($user->isValid((object) [])), "\n"; // prints: false
```

## Derive before `refine` and `transform`

Call the methods above before `refine` or `transform`. After either one, they throw a `LogicException`, and so does `merge` with an object schema that has one:

```php
use Esliph\Validator\V;

$base = V::object(['a' => V::int(), 'b' => V::int()]);

$picked = $base->pick(['a'])->refine(fn($value) => $value->a > 0);

echo json_encode($picked->isValid((object) ['a' => 1])), "\n"; // prints: true

try {
  $base->refine(fn($value) => true)->pick(['a']);
} catch (LogicException $e) {
  echo get_class($e), "\n"; // prints: LogicException
}
```

If you need the same check on several derived schemas, add it to each one after deriving.
