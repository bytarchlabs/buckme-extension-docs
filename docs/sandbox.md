# The sandbox

An extension runs in your process with the full Flutter Material bridge, so
it can build any UI the host can. What it must not reach is the host's
private state (keys, tokens, the raw database) or anything outside the
declared permissions. Two rings enforce that, both in the host.

## Ring 1: the interpreter's sandbox

Extension source runs on an embedded Dart interpreter whose default
permissions deny the dangerous parts of the platform:

- No filesystem. `dart:io` fails at import; a script that tries it gets a
  runtime error, not host data.
- No sockets, no network in the interpreter itself.
- No process execution.
- No isolates.
- No arbitrary pub.dev packages: only the bridged surface (Material
  widgets, `dart:math`, `dart:convert`, `Future`/`Timer`).

The interpreter is the inner ring because it is what the extension's code
actually runs on. A bug in your extension's Dart is contained by it; a
deliberate attempt to reach `dart:io` is contained by it too.

## Ring 2: the host API's permission checks

The only host functionality an extension can reach is the documented host
API (`package:ext_api/ext_api.dart`, or a bundled copy of the stub it
imports relatively). At load time the host replaces the stub with a
generated wrapper whose functions call one stateless native dispatcher
(`buckmeHostCall`) with the extension id embedded. The dispatcher looks up
that extension's own host API instance, and every call checks the
extension's granted permissions first.

Consequences worth knowing:

- **The extension never receives a host object.** There is nothing to walk
  from a widget or a callback to the host's internals; only top-level
  functions in the wrapper, routed by id.
- **One extension cannot impersonate another.** The dispatcher is routed by
  the id baked into the generated wrapper, and bundles that import the
  dispatcher library directly are rejected at load. A bundle cannot call
  `buckmeHostCall` with someone else's id.
- **Revocation is immediate.** A permission the user revoked is gone from
  the effective grants; the next call throws
  `ExtensionPermissionException` and is logged to the extension's log.
- **Uninstall forgets the live API.** The registry entry for an
  uninstalled id is dropped; a straggler callback from that extension
  fails instead of silently keeping its grants.

## What extensions can never reach

The app's private keys, the peer identity, tokens, the raw SQLite database,
other extensions' storage, and anything outside the host API table. Storage
is namespaced under the extension id inside the host's preferences, so even
a hostile extension cannot read another extension's keys or the host's own.

## What is trusted anyway

The host does not review extension source. The user chooses which repos to
install; the sandbox and the permission checks are the enforcement, not a
review process. An extension that asks for `network` and exfiltrates the
weather to its own server is within its granted rights — the manifest and
the install-time permission screen are how the user decides that.

## Load-time rejection

A bundle is rejected before it runs when:

- The manifest is invalid (see [the manifest](manifest.md)).
- The entrypoint or a transitively imported file is missing.
- An import escapes the bundle: absolute paths, `..`, backslash paths,
  any other URI scheme, or `package:buckme_host/host.dart` (the dispatcher
  library).

A rejected bundle shows the reason; nothing from it is interpreted.

## Known limitations (summary)

- Only bridged APIs; no arbitrary pub.dev packages.
- No native plugins, no `dart:io`, no isolates.
- Interpreted performance is materially slower than compiled Dart.
- The Material bridge is generated against a specific Flutter version
  (3.47.x); a Flutter upgrade that changes bridged APIs requires
  regenerating the bridge surface.
- The interpreter is a third-party package (`tom_d4rt_flutter`); if it is
  abandoned, the extension runtime needs a replacement or a freeze on the
  Flutter version.
