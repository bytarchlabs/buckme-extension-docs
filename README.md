# Building BuckMe extensions

BuckMe extensions are small Dart programs that run **inside** the app. They
build real Flutter widgets, call a small permission-gated host API, and are
distributed as plain source bundles through GitHub Releases.

This repo is the documentation for writing one. No server, no SDK install,
no Android build: a text editor and a GitHub account are enough.

## Start here

| Doc | What it covers |
| --- | --- |
| [Getting started](docs/getting-started.md) | Your first extension in five files, installable in minutes |
| [The manifest](docs/manifest.md) | Every field, the validation rules, versioning |
| [The host API](docs/host-api.md) | `hostFetch`, `hostStorage*`, `hostNotify`, profile and transactions, permissions |
| [Widgets and UI](docs/widgets.md) | What is bridged, `StatefulWidget` + `setState`, lists, text input, themes, layout |
| [State and async](docs/state-and-async.md) | `await`, timers, `setState` across async gaps, `mounted` |
| [Testing locally](docs/testing.md) | The CLI validator, what it catches, what it cannot |
| [Publishing](docs/publishing.md) | Packaging, GitHub Releases, the `__` asset naming, tags |
| [The sandbox](docs/sandbox.md) | What the interpreter forbids, why, and the two security rings |

## The one-minute shape

An extension is a folder with a manifest and Dart source:

```
my_extension/
  manifest.json
  lib/main.dart      # Widget build(BuildContext context) { ... }
  lib/ext_api.dart   # the host API stub (copy from the example, never runs)
```

`manifest.json`:

```json
{
  "id": "com.example.myext",
  "name": "My Extension",
  "version": "1.0.0",
  "description": "What it does.",
  "publisher": "Your Name",
  "entrypoint": "lib/main.dart",
  "extensionApiVersion": 1,
  "permissions": ["network"]
}
```

The entrypoint declares a top-level `Widget build(BuildContext context)` and
returns widgets the host renders inside its own app.

## Where to copy from

The working example is in the app repo:
[`examples/weather_extension/`](https://github.com/bytarchlabs/buckme/tree/main/examples/weather_extension)
— a card that fetches a 7-day forecast from a real keyless weather API, with
a `StatefulWidget`, `setState`, async/await, and a bar chart built from
containers. The registry repo
([`bytarchlabs/buckme-extensions`](https://github.com/bytarchlabs/buckme-extensions))
shows what a published release looks like.

## Model and limits (read once)

- The app is AOT-compiled, so extension code runs on an embedded Dart
  interpreter with a generated Flutter Material bridge. The surface you get
  is the Material widgets listed in [widgets](docs/widgets.md), plus
  `dart:math`, `dart:convert`, and `Future`/`Timer` — not arbitrary pub.dev
  packages.
- No `dart:io`, no sockets, no isolates, no filesystem, no native plugins.
  Network and storage go through the host API with permission checks.
- Interpreted code is slower than compiled Dart. Keep per-frame work
  bounded.

The full architecture notes live in the app repo:
[`docs/extensions/architecture.md`](https://github.com/bytarchlabs/buckme/tree/main/docs/extensions).

## The two rules that catch everyone

1. **`build` must be synchronous.** It is called like any widget `build`:
   return a widget now, start async work in callbacks (`onPressed`,
   `initState`), and `setState` when it lands.
2. **`import 'ext_api.dart';` is a stub, not the implementation.** The host
   replaces it at load with a generated wrapper bound to your extension.
   Keep the copy in your repo analyzable; never call its throwing bodies.
