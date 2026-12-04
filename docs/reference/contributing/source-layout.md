# Source layout

Where each part of the repository lives and what it holds.

## Namespaces

| Namespace | Folder | Shipped in the Composer package |
|---|---|---|
| `Esliph\Validator\` | `src/` | yes |
| `Esliph\Validator\Tests\` | `tests/` | no |
| `Esliph\Validator\Benchmarks\` | `benchmarks/` | no |

The Packagist archive holds `src/`, `composer.json`, `LICENSE`, `README.md` and `CHANGELOG.md`.

## `src/`

| Path | Holds |
|---|---|
| `src/V.php` | `V`, the static factory and the only public entry point |
| `src/Schemas/` | `Schema`, `CoercibleSchema`, `MixedSchema`, `NullSchema`, `LiteralSchema`, `EnumSchema` |
| `src/Schemas/Primitive/` | `StringSchema`, `NumberSchema`, `IntegerSchema`, `FloatSchema`, `BooleanSchema`, `DateSchema` |
| `src/Schemas/Complex/` | `ObjectSchema`, `ArraySchema`, `UnionSchema` |
| `src/Validation/` | `Rule` |
| `src/Results/` | `ParseResult` |
| `src/Errors/` | `Issue`, `ValidatorException` |

## Factories of `V`

| Factory | Class |
|---|---|
| `V::string()` | `Schemas\Primitive\StringSchema` |
| `V::int()` | `Schemas\Primitive\IntegerSchema` |
| `V::float()` | `Schemas\Primitive\FloatSchema` |
| `V::number()` | `Schemas\Primitive\NumberSchema` |
| `V::boolean()` | `Schemas\Primitive\BooleanSchema` |
| `V::date()` | `Schemas\Primitive\DateSchema` |
| `V::object()` | `Schemas\Complex\ObjectSchema` |
| `V::_array()` | `Schemas\Complex\ArraySchema` |
| `V::union()` | `Schemas\Complex\UnionSchema` |
| `V::literal()` | `Schemas\LiteralSchema` |
| `V::enum()` | `Schemas\EnumSchema` |
| `V::null()` | `Schemas\NullSchema` |
| `V::mixed()` | `Schemas\MixedSchema` |

`V::_array()` and `Schema::_default()` start with an underscore because `array` and `default` are reserved words in PHP.

## Other folders

| Path | Holds |
|---|---|
| `tests/Schemas/` | the test classes and their [base classes](test-base-classes.md) |
| `benchmarks/` | the PHPBench subjects, `*Bench.php`, and `bootstrap.php` |
| `docker/`, `Dockerfile`, `docker-compose.yml`, `Makefile` | the container the commands run in; see [Tooling](tooling.md) |
| `.github/workflows/` | `ci.yml` (tests and PHPStan) and `release.yml` (GitHub Release from a `vX.Y.Z` tag) |
| `docs/` | this documentation |
