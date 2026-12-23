# BuckMe Extension Documentation

This repo documents how to build
[BuckMe](https://github.com/bytarchlabs/buckme) extensions: small Dart
programs that run inside the app with the permissions the user approves.
It is written for the person (or agent) writing an extension, and for the
future agent that has to update it.

The working extensions live in the registry repo:
[bytarchlabs/buckme-extensions](https://github.com/bytarchlabs/buckme-extensions).

## What is here

| Path | What it covers | Last verified |
| --- | --- | --- |
| `docs/getting-started.md` | First extension in 8 steps: manifest, stub, entrypoint, install, interactivity, a host call, validate, publish | 2026-12-23 |
| `docs/manifest.md` | Every manifest field with its validation rules, permissions table, versioning | 2026-12-23 |
| `docs/host-api.md` | All 12 host API functions, the stub to copy, storage namespacing, network rules | 2026-12-23 |
| `docs/widgets.md` | The bridged widget surface, StatefulWidget + setState, lists, text input, theming | 2026-12-23 |
| `docs/state-and-async.md` | `build` must be sync, `mounted` after every await, timers, error behavior | 2026-12-23 |
| `docs/testing.md` | The CLI validator, what it cannot catch, the extension log, the reinstall loop | 2026-12-23 |
| `docs/publishing.md` | Packaging, `__` asset naming, release tags, updates | 2026-12-23 |
| `docs/sandbox.md` | The two security rings, load-time rejection, known limitations | 2026-12-23 |

The extension API version these docs describe is **1** (`extensionApiVersion: 1`).
A manifest asking for a later version is rejected by the host, so the docs
cannot silently drift past what the app accepts.

## Where the truth lives

These docs describe behavior implemented in the app repo. When they
disagree, the code wins, and these are the files to check:

| Doc topic | Source of truth |
| --- | --- |
| Manifest fields and validation | `lib/extensions/manifest.dart` |
| Host API functions and permissions | `lib/extensions/host_api.dart`, `lib/extensions/permissions.dart` |
| The interpreter, load, and the dispatcher | `lib/extensions/runtime.dart`, `lib/extensions/bundle_paths.dart` |
| Install / uninstall / revocations | `lib/extensions/manager.dart` |
| The bridged widget surface | generated in `tom_d4rt_flutter` (the `bridges/*.b.dart` files) |
| The CLI validator and packager | `tool/extension_cli.dart` |
| Architecture and security model | app repo `docs/extensions/architecture.md` |
| A working example | app repo `examples/weather_extension/` |

## For future agents

- **Verify against the code, not the docs, before changing a claim.** The
  table above says which file implements each topic. The docs were written
  from those files on 2026-12-23; a later commit may have changed a limit
  (the fetch cap, the storage caps, the permission list).
- **The example is the executable contract.** `examples/weather_extension/`
  in the app repo is tested in CI (the render test drives the real
  interpreter through it). If a doc example stops matching it, fix the doc
  or the example, not neither.
- **The host API stub is generated, not imported.** `lib/ext_api.dart` in
  an extension is a local copy of the signatures so the file analyzes
  standalone. The host replaces it at load with a wrapper bound to the
  extension id. Docs describing "the stub runs" are wrong; it never runs.
- **Do not invent host API functions.** If a function is not in
  `docs/host-api.md` and not in `lib/extensions/host_api.dart`, it does not
  exist. The `navigation` permission is reserved and has no function yet.
- **Relative imports resolve against the importing file's folder.**
  `lib/main.dart` + `import 'ext_api.dart'` -> `lib/ext_api.dart`. Absolute
  paths, `..`, and other URI schemes are rejected at load. This is the
  single most common install failure.
- **The marketplace is a GitHub client.** A release is discoverable when
  the repo is public, the tag is `<id>@<version>`, and the assets carry a
  valid manifest. There is no server and no review.
- **Update the "Last verified" column** when you re-check a page against
  the code. A doc that cannot be dated cannot be trusted.

## Building the docs

Nothing to build: plain markdown, readable on GitHub. If a hosted site is
wanted later, a `mkdocs.yml` on top of these files is the whole change.

## Reporting a doc bug

Open an issue on this repo, or fix it and open a PR. If the doc disagrees
with the code, the fix is either the doc or the code; say which in the PR
description.
