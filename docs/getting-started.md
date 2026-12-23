# Getting started

This walks through a minimal extension that builds and renders, then a
second one that talks to the host. At the end you will have an installed,
working extension on your phone.

## What you need

- A text editor.
- A phone with BuckMe installed, or the BuckMe **Extensions** screen open in
  the app you are developing against.
- A GitHub account when you are ready to publish (not needed to test
  locally).

## 1. Create the folder

```
my_extension/
  manifest.json
  lib/main.dart
  lib/ext_api.dart
```

## 2. The manifest

`manifest.json` tells the host what the extension is, which file is the
entrypoint, and which permissions it wants:

```json
{
  "id": "com.example.hello",
  "name": "Hello",
  "version": "1.0.0",
  "description": "A greeting card.",
  "publisher": "Your Name",
  "entrypoint": "lib/main.dart",
  "extensionApiVersion": 1,
  "permissions": []
}
```

Rules the host enforces at install (see [the manifest](manifest.md)):

- `id` is reverse-domain and lowercase: `com.yourname.yourext`.
- `version` is `major.minor.patch`.
- `entrypoint` is a relative path inside the bundle, no `..`, no leading `/`.
- `extensionApiVersion` must equal `1` (the current host API version).
- `permissions` is a list of names from the [host API](host-api.md) table.
  An unknown name is an error, never silently ignored.

## 3. The host API stub

`lib/ext_api.dart` is a local copy of the host API contract so your file
analyzes and is editable standalone. The host replaces it at load with a
generated wrapper bound to your extension, so the throwing bodies never run.

For this first extension, an empty stub is enough:

```dart
// Host API for BuckMe extensions.
//
// The real implementations are provided by the host at runtime (they are
// registered as native functions under this library URI); this stub exists
// so the extension's Dart file can be analyzed and edited standalone. It is
// never the code that runs.
```

When you add host calls, copy the matching signatures from
[the host API](host-api.md) into this file.

## 4. The entrypoint

`lib/main.dart` declares a top-level `build` that returns a widget:

```dart
import 'package:flutter/material.dart';

import 'ext_api.dart';

Widget build(BuildContext context) {
  return Center(
    child: Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        const Icon(Icons.wb_sunny_rounded, color: Colors.amber, size: 44),
        const SizedBox(height: 12),
        const Text('Hello from an extension!',
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
        const SizedBox(height: 8),
        Text('Running inside BuckMe.',
            style: TextStyle(color: Colors.grey.shade600)),
      ],
    ),
  );
}
```

That is the whole extension.

## 5. Install it locally

Open **Settings → Extensions → Install** in BuckMe, pick `manifest.json` and
the `.dart` files together, and confirm. The host validates the manifest and
entrypoint, then lists the extension. Open it: your widget renders.

If the install rejects the bundle, the error names the field that failed
(the id shape, the version, the entrypoint, an unknown permission). Fix and
retry.

## 6. Make it interactive

Swap in a `StatefulWidget` so the extension can respond to taps:

```dart
import 'package:flutter/material.dart';

import 'ext_api.dart';

Widget build(BuildContext context) => const HelloCard();

class HelloCard extends StatefulWidget {
  const HelloCard({super.key});

  @override
  State<HelloCard> createState() => _HelloCardState();
}

class _HelloCardState extends State<HelloCard> {
  int _taps = 0;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text('Tapped $_taps times',
              style: const TextStyle(fontSize: 20)),
          const SizedBox(height: 12),
          ElevatedButton(
            onPressed: () => setState(() => _taps++),
            child: const Text('Tap me'),
          ),
        ],
      ),
    );
  }
}
```

`setState` works exactly as it does in a normal Flutter app. Uninstall the
old version from **Extensions**, install the new bundle, reopen.

## 7. Add a host call

Give the extension something only the host can do. First declare the
permission in `manifest.json`:

```json
"permissions": ["storage"]
```

Add the matching signatures to `lib/ext_api.dart`:

```dart
Future<void> hostStorageSet(String key, String value) =>
    throw UnimplementedError();
Future<String> hostStorageGet(String key) => throw UnimplementedError();
```

Then use them in the widget (storage is namespaced under your extension id,
so you never see another extension's keys):

```dart
Future<void> _save() async {
  await hostStorageSet('taps', '$_taps');
}

Future<void> _load() async {
  final saved = await hostStorageGet('taps');
  if (!mounted) return;
  setState(() => _taps = int.tryParse(saved) ?? 0);
}
```

Call `_load()` from `initState` and `_save()` from the button's `onPressed`.
The host checks the grant on every call; without the `storage` permission
the call throws, and the host logs the error to your extension's log.

## 8. Validate and publish

Run the packager's validate step before publishing:

```bash
dart run tool/extension_cli.dart validate my_extension
```

Then follow [publishing](publishing.md): package the folder, attach the
assets to a GitHub Release tagged `<id>@<version>` in a public repo, and
add the repo in **Settings → Extensions → Marketplace**.

## What to read next

- [The host API](host-api.md) for every function and its permission.
- [Widgets and UI](widgets.md) for the bridged widget surface.
- [State and async](state-and-async.md) for `await`, `Timer`, and the
  `mounted` pattern.
