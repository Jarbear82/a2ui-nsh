# Contributing to a2ui-nsh

Thanks for contributing. This project is an A2UI 1.0 renderer for Native Shell
(`nsh`). Keep changes small, tested, and aligned with the protocol.

## Prerequisites

Install the prerequisites listed in the [README](README.md#install): `nsh` 0.11.0, `just` 1.29.0 or newer, and Git. No Node.js or npm install is needed.

```bash
curl -fsSL https://nsh.dev/install.sh | NSH_VERSION=v0.11.0 sh
```

## Workflow

1. Fork and branch from `main`.
2. Make a focused change; update `docs/` when behavior or commands change.
3. Run `just check` and `just test` from the repository root.
4. Open a pull request with a clear description of the change and how it was tested.

`just test` is required. Use `just conformance` for protocol changes, and
`just test-tui` / `just test-web` when those targets are affected.

## Code guidelines

See [AGENTS.md](AGENTS.md) for setup details, code layout, and A2UI conformance
rules. In short:

- Keep `src/core/` pure TypeScript with no `nsh` or DOM imports.
- Do not invent A2UI protocol fields or Basic Catalog props.
- Prefer tests with every behavior change.
- Do not add npm packages; the runtime stays dependency-free.

## License

By contributing, you agree that your contributions will be licensed under the
[Apache License 2.0](LICENSE).
