# a2ui-nsh

An [A2UI 1.0](https://a2ui.org/) renderer for [Native Shell (`nsh`)](https://github.com/longbridge/nsh). It turns declarative A2UI JSON messages into native TSX controls, so an agent can describe an interface without sending executable UI code.

The project includes a zero-dependency TypeScript protocol core, an `nsh` signal-store bridge, a TSX renderer, all 18 Basic Catalog v1 components, upstream conformance tests, and an ERP Customers example.

## Status

Version 0.1.0 implements A2UI 1.0 against `nsh` 0.11.0. On `nsh` 0.11.0, type checks, headless tests, the pinned Google A2UI C1–C6 conformance suites and bundle builds pass on Linux. On `nsh` 0.7.2, the pinned Google A2UI C1–C6 conformance suites and automated macOS, TUI, and Web/WASM checks passed. The conformance scope and documented skips are listed in [`docs/conformance.md`](docs/conformance.md).

Verification currently covers macOS AppKit, terminal TUI, Web/WASM, the iOS simulator, and the Android emulator. The phone trial in [`examples/xl-phones/`](examples/xl-phones/) is the first iOS/Android check; other platforms supported by `nsh` are not verified by this project.

## Basic Catalog components

All 18 A2UI Basic Catalog v1 components are implemented:

- Display and layout: `Text`, `Image`, `Icon`, `Row`, `Column`, `Card`, `Divider`
- Collections and navigation: `List`, `Tabs`, `Modal`
- Inputs and actions: `Button`, `TextField`, `CheckBox`, `ChoicePicker`, `DateTimeInput`, `Slider`
- Media: `Video`, `AudioPlayer`

The protocol core also implements the 14 standard Basic Catalog functions and `@index`, data binding and expressions, validation, actions, renderer/agent function calls, and multiple catalogs.

## Install

Prerequisites:

- [`nsh` 0.11.0](https://github.com/longbridge/nsh)
- [`just`](https://github.com/casey/just) 1.29.0 or newer
- Git, to fetch the external A2UI conformance suites

No Node.js or npm packages are required.

Install the pinned `nsh` release on macOS or Linux using the official installer:

```bash
curl -fsSL https://nsh.dev/install.sh | NSH_VERSION=v0.11.0 sh
```

For TUI, Web, iOS and Android development, install the corresponding runtimes once:

```bash
nsh component add tui
nsh component add web
nsh component add ios
nsh component add android
```

## Development tools

| Tool | Version | Role | License |
|---|---|---|---|
| [`nsh`](https://github.com/longbridge/nsh) | 0.11.0 (pinned) | Native runtime, TSX toolchain, and test runners | Apache-2.0 |
| [`just`](https://github.com/casey/just) | 1.29.0 or newer | Task recipes | CC0-1.0 |
| [`gitleaks`](https://github.com/gitleaks/gitleaks) | 8.30.1 (pinned) | Secret scanning through the pre-commit hook | MIT |
| [`jq`](https://github.com/jqlang/jq) | 1.8.2 (tested) | JSON checks in the TUI test recipe | MIT |

## Quick start

```bash
git clone <repository-url> a2ui-nsh
cd a2ui-nsh
just check
just test
```

## Build and test

```bash
just check
just test
just conformance
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
