# AGENTS.md

This file provides guidance to Agents when working with code in this repository.

`esliph/validator` is a Zod-inspired data validation library for PHP (>= 8.3, no runtime dependencies). PHP and Composer are not expected on the host: everything runs through Docker via the `Makefile`. Use `make test` for the PHPUnit suite and `make analyse` for PHPStan. The other targets are in [docs/reference/contributing/tooling.md](docs/reference/contributing/tooling.md).

## Read before you change

| If you are… | Read |
|---|---|
| finding your way around the code | [docs/reference/contributing/source-layout.md](docs/reference/contributing/source-layout.md) |
| changing how a value is parsed or the order of the steps | [docs/explanation/parse-pipeline.md](docs/explanation/parse-pipeline.md) |
| working on a schema class or on coercion | [docs/explanation/schema-hierarchy.md](docs/explanation/schema-hierarchy.md), [docs/reference/contributing/schema-internals.md](docs/reference/contributing/schema-internals.md) |
| creating an `Issue` or a `Rule`, or changing a message | [docs/explanation/error-model.md](docs/explanation/error-model.md), [docs/reference/issue-codes.md](docs/reference/issue-codes.md) |
| touching immutability, the union report or `strip` | [docs/explanation/design-decisions.md](docs/explanation/design-decisions.md) |
| adding a rule, an issue code or a schema | [docs/how-to/contributing/](docs/how-to/contributing/) |
| writing or changing tests | [docs/reference/contributing/test-base-classes.md](docs/reference/contributing/test-base-classes.md) |
| running tests, static analysis, coverage or benchmarks | [docs/reference/contributing/tooling.md](docs/reference/contributing/tooling.md) |
| using the public API in an example | [docs/reference/schemas.md](docs/reference/schemas.md) |
| changing documentation | [docs/README.md](docs/README.md): a page has one type (tutorial, how-to, reference or explanation); contributor pages go in the `contributing/` subfolder of their type |
