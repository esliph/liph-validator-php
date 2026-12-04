# esliph/validator

[![CI](https://github.com/esliph/liph-validator-php/actions/workflows/ci.yml/badge.svg)](https://github.com/esliph/liph-validator-php/actions/workflows/ci.yml)
[![Packagist Version](https://img.shields.io/packagist/v/esliph/validator)](https://packagist.org/packages/esliph/validator)
[![PHP](https://img.shields.io/badge/php-%3E%3D8.3-777bb4)](composer.json)
[![License](https://img.shields.io/github/license/esliph/liph-validator-php)](LICENSE)

A data validation library for PHP, inspired by [Zod](https://zod.dev). You describe the shape of your data once, and the schema validates it, converts it and reports every problem in one pass.

- Immutable, chainable schemas built from one entry point, `V`.
- Every issue of a parse at once, each with a path, a message and a code.
- Form, query string and JSON input through `coerce()`.
- PHP 8.3 or newer, no runtime dependencies. Tested on PHP 8.3, 8.4 and 8.5.

## Installation

```sh
composer require esliph/validator
```

## Example

```php
use Esliph\Validator\Errors\ValidatorException;
use Esliph\Validator\V;

$signup = V::object([
  'name' => V::string()->trim()->min(2),
  'email' => V::string()->email(),
  'age' => V::int()->coerce()->min(18)->optional(),
])->coerce();

$user = $signup->parse(['name' => ' Ada ', 'email' => 'ada@example.com', 'age' => '36']);

echo json_encode($user), "\n"; // prints: {"name":"Ada","email":"ada@example.com","age":36}

try {
  $signup->parse(['name' => 'A', 'email' => 'not-an-email']);
} catch (ValidatorException $e) {
  echo json_encode($e->getFlatMessages()), "\n"; // prints: {"name":"Must be at least 2 characters","email":"Invalid email address"}
}
```

## Documentation

The [documentation](https://github.com/esliph/liph-validator-php/blob/master/docs/README.md) has a tutorial, how-to guides, a reference of every method and issue code, and explanations of the design.

- First time here: [Validate your first object](https://github.com/esliph/liph-validator-php/blob/master/docs/tutorials/first-schema.md).
- Looking up a method: [Schemas](https://github.com/esliph/liph-validator-php/blob/master/docs/reference/schemas.md).

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: it explains the branches, the commit format and how to run the checks. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
