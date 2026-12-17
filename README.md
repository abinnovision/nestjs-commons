# abinnovision/nestjs-commons

[![Build](https://github.com/abinnovision/nestjs-commons/actions/workflows/build.yaml/badge.svg)](https://github.com/abinnovision/nestjs-commons/actions/workflows/build.yaml)

A collection of common packages for NestJS.

## Goals

The packages in this repo share a deliberate house style:

- **Class-based DI** — no string tokens; injection sites are typed and refactor-safe.
- **Schema-driven types** — Standard Schema (Zod, ArkType, …) and TypeScript module augmentation, not call-site generics.
- **Testable by default** — every public token is `overrideProvider`-friendly; dedicated fakes where it helps.
- **Thin wrappers** — we glue best-in-class upstream libraries into Nest, not replace them.

## Packages

| Package                                                   | Version                                                                                                                                                 | Downloads                                                                                                                                                      | Description                                                                                                                            |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| [`@abinnovision/nestjs-configx`](/packages/configx)       | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-configx?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-configx)       | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-configx?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-configx)       | Type-safe configuration for NestJS using Standard Schema.                                                                              |
| [`@abinnovision/nestjs-exceptions`](/packages/exceptions) | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-exceptions?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-exceptions) | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-exceptions?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-exceptions) | Standardized NestJS exception handling with entity-focused exceptions, HTTP awareness, and built-in support for GraphQL and REST APIs. |
| [`@abinnovision/nestjs-flydrive`](/packages/flydrive)     | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-flydrive?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-flydrive)     | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-flydrive?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-flydrive)     | NestJS integration for flydrive with class-token disks, eager fail-fast startup, and a fakes API for tests.                            |
| [`@abinnovision/nestjs-hatchet`](/packages/hatchet)       | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-hatchet?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-hatchet)       | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-hatchet?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-hatchet)       | NestJS integration for Hatchet workflow orchestration.                                                                                 |
| [`@abinnovision/nestjs-healthz`](/packages/healthz)       | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-healthz?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-healthz)       | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-healthz?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-healthz)       | Self-mounting health check module with cross-module attestor discovery and Kubernetes-style probes.                                    |
| [`@abinnovision/nestjs-i18n`](/packages/i18n)             | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-i18n?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-i18n)             | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-i18n?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-i18n)             | Type-safe backend i18n for NestJS with ICU MessageFormat catalogs, request locale resolution, and localized exceptions.                |
| [`@abinnovision/nestjs-toolkit`](/packages/toolkit)       | [![npm](https://img.shields.io/npm/v/@abinnovision/nestjs-toolkit?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-toolkit)       | [![downloads](https://img.shields.io/npm/dm/@abinnovision/nestjs-toolkit?style=flat-square)](https://www.npmjs.com/package/@abinnovision/nestjs-toolkit)       | NestJS utility library providing Remeda functional helpers, string manipulation, and UUID operations for common development tasks.     |

See each package README for installation and usage instructions.

## Compatibility

- **NestJS** 11+
- **Node.js** 24+
- **Module formats** — ESM and CJS dual builds; types for both
- **License** — Apache-2.0

## Examples

Runnable Nest apps under [`examples/`](./examples):

- [`configuration`](./examples/configuration) — `@abinnovision/nestjs-configx` end-to-end.
- [`hatchet-integration`](./examples/hatchet-integration) — `@abinnovision/nestjs-hatchet` workflows + events.

## Releasing

Each package is versioned independently with [tallyrelease](https://github.com/abinnovision/tallyrelease); versions in the table above are not aligned.

- Every merge to `main` publishes the changed packages as prereleases to the npm `beta` dist-tag.
- tallyrelease keeps one release PR per package open. Merging it tags `nestjs-<package>-v<version>` and publishes the stable release to `latest`.
- While a package is below 1.0, breaking changes and features give a minor bump. Use a `Release-As: <package>@1.0.0` commit footer to release 1.0.
- New packages under `packages/` are picked up by the `packages/*` unit in [`tallyrelease.yaml`](./tallyrelease.yaml).

## Development

Yarn 4 monorepo with [Turbo](https://turbo.build/).

### Prerequisites

- [mise](https://mise.jdx.dev/), which installs Node.js, Yarn, hk, shellcheck and shfmt in
  their pinned versions (see [`.config/mise.toml`](.config/mise.toml))
- Docker (for hatchet integration tests)

### Setup

```bash
mise install
mise run setup-dev
```

`mise run setup-dev` installs the dependencies and the git hooks. [hk](https://hk.jdx.dev/)
runs the hooks (`.config/hk.pkl`): formatters and linters on pre-commit, the conventional
commit format on commit-msg.

For hatchet integration tests, copy the example env file and start the required services:

```bash
cp .env.example .env
docker compose up -d
```

### Commands

```bash
yarn build          # Build all packages
yarn check          # Lint + format checks
yarn fix            # Auto-fix lint/format
yarn test           # Run all tests
yarn test-unit      # Run unit tests only
```

## License

Apache-2.0
