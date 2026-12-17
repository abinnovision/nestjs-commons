# nestjs-commons

Issues for this repository live in the Linear team **abi software**.

## Toolchain

`.config/mise.toml` is the only toolchain version pin. Yarn's version comes from
`packageManager` in `package.json`. `mise run setup-dev` installs the dependencies and the
git hooks.

[hk](https://hk.jdx.dev/) runs the git hooks (`.config/hk.pkl`): formatters and linters on
pre-commit, conventional commit format on commit-msg. When a hook fails, fix the cause
instead of skipping it.

Published `@abinnovision/nestjs-*` packages in `packages/` build with tsdown.

## Commands

```bash
yarn build      # Build all packages
yarn check      # Lint, format and type checks (read-only)
yarn fix        # Fix lint and format issues
yarn test-unit  # Run unit tests
```
