# Testing locally

There is no emulator requirement and no Android build to test an extension:
the host validates the bundle at install, and the interpreter's errors show
up in the extension's own log. The CLI validator catches the structural
problems before you ever open the app.

## The CLI validator

From a checkout of the app repo (the CLI ships with it):

```bash
dart run tool/extension_cli.dart validate my_extension
```

It checks, in order:

- The manifest parses, every required field is present, and each field
  passes its rule (id shape, semver, entrypoint path, API version, known
  permissions).
- The entrypoint file exists.
- The entrypoint's import graph resolves: relative imports against the
  importing file's folder, and nothing escaping the bundle (absolute paths,
  `..`, backslash paths, other URI schemes). A missing import is reported
  with its resolved path, e.g.
  `Import "ext_api.dart" is not part of the extension bundle` means the
  file `lib/ext_api.dart` is not in the folder you are packaging.

`validate` is exactly what install runs, so a bundle that passes here
installs.

## What the validator cannot catch

The validator is static. It does not run your code, so it cannot tell you:

- Whether a widget you named is actually bridged. An unbridged widget fails
  at load with `Type 'X' not found` in the extension log.
- Whether your logic is correct, whether a `Future` is awaited, or whether
  you called `setState` after dispose.
- Whether the extension renders at all.

For those, install the bundle and open the extension screen. A load failure
shows an error card with a user-safe message; the raw error is in the
extension's log (**Extensions → tap the extension → Log**).

## Reading the extension log

Every extension gets a 200-line log ring. The host writes load failures and
permission-denied calls there, and your own `hostLog('...')` calls join the
same stream. When an extension renders blank or a button does nothing, the
log is the first place to look.

## A fast iteration loop

1. Edit the source in your extension folder.
2. `dart run tool/extension_cli.dart validate my_extension`.
3. In BuckMe: **Extensions → tap the extension → Update** (install the same
   id again), or uninstall and install.
4. Open the extension. Read the log if anything is off.

There is no hot reload; each change is a reinstall. Keeping the bundle in a
folder you can re-package in one command is worth it.

## Testing on the device

The app's own test suite drives the real interpreter against the shipped
Weather example (it renders the card and taps nothing). For your own
extension, the render test on the phone is the same thing: install, open,
look at the screen, check the log.

If you are developing against the app repo itself, the render test in
`test/extensions_test.dart` shows the pattern: build the manifest + sources
map, call `ExtensionRuntime.instance.build(...)`, and assert on the widget
tree. You can copy that test and point it at your bundle to catch load
errors in CI instead of on the phone.

## What to read next

- [Publishing](publishing.md) when the extension works.
- [The sandbox](sandbox.md) for the errors the interpreter throws when you
  step outside it.
