# How to create a schema

This guide adds a type the library does not have, using a hex color as the example. The hooks and helpers it uses are in [Schema internals](../../reference/contributing/schema-internals.md).

1. Choose the base class:
   - `Schema` for a type that never converts its input;
   - `CoercibleSchema` for a type that reads strings from forms or JSON;
   - `NumberSchema` for a numeric type.
2. Implement `parseType`. Check the type only. Build the wrong-type issue with `$this->typeIssue(...)` and any other issue with `$this->issue(...)`, passing `$input`.
3. If the base is `CoercibleSchema`, override `coerceInput`. Return the converted value, `null` for a blank field, or the value unchanged; never throw.
4. Override `messageCodes()` with the codes the class emits. Mark every override with `#[Override]`.

   This class follows steps 1 to 4 and runs as it is:

   ```php
   use Esliph\Validator\Results\ParseResult;
   use Esliph\Validator\Schemas\Schema;

   final class HexColorSchema extends Schema {

     #[Override]
     protected static function messageCodes(): array {
       return [...parent::messageCodes(), 'invalid_format'];
     }

     #[Override]
     protected function parseType(mixed $value, array $path, mixed $input): ParseResult {
       if (!is_string($value)) {
         return ParseResult::fail($this->typeIssue('string', $input, $path));
       }

       if (preg_match('/^#[0-9a-f]{6}\z/i', $value) !== 1) {
         return ParseResult::fail($this->issue('invalid_format', 'Invalid hex color', $input, $path));
       }

       return ParseResult::ok($value);
     }
   }

   $schema = new HexColorSchema();

   echo $schema->parse('#ff0000'), "\n"; // prints: #ff0000
   echo $schema->safeParse('red')->issues[0]->message, "\n"; // prints: Invalid hex color
   echo $schema->safeParse(5)->issues[0]->message, "\n"; // prints: Expected string, received int
   ```

5. Add a factory method to `V`.
6. Create the test class on the base that matches, using the "Extend when" field of [Test base classes](../../reference/contributing/test-base-classes.md).
7. Add a section to [the schema reference](../../reference/schemas.md), the class to [Source layout](../../reference/contributing/source-layout.md), and a line to `CHANGELOG.md`.
8. Run `make test` and `make analyse`. Both pass.
