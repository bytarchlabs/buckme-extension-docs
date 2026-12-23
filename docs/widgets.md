# Widgets and UI

Extension code builds real Flutter widgets through a generated Material
bridge. The widget you return from `build(BuildContext context)` is a
genuine Flutter widget in the host's tree, rendered natively — not a
simulation, not JSON.

## The bridged surface

You get the Flutter Material widget set a typical screen needs:

- **Layout**: `Center`, `Column`, `Row`, `Stack`, `Padding`, `SizedBox`,
  `Container`, `Expanded`, `Flexible`, `Align`, `Wrap`, `ListView`,
  `SingleChildScrollView`.
- **Material components**: `Scaffold`, `AppBar`, `Card`, `ElevatedButton`
  (including `.icon`), `TextButton`, `IconButton`, `FloatingActionButton`,
  `TextField`, `Text`, `Icon`, `Chip`, `Divider`, `CircularProgressIndicator`,
  `LinearProgressIndicator`, `Switch`, `Checkbox`, `Slider`, `AlertDialog`
  and friends.
- **Theming**: `Theme.of(context)`, `ColorScheme`, `TextTheme`, `Colors`,
  `TextStyle`, `EdgeInsets`, `BorderRadius`, `BoxDecoration`.

`dart:math` and `dart:convert` are available (as `Random`, `min`/`max`,
`jsonEncode`/`jsonDecode`), and so are `Future`, `Timer`, and
`DateTime`.

What is **not** bridged: arbitrary pub.dev packages (`fl_chart`,
`geolocator`, `http`, `provider`, ...), platform channels, custom paint
beyond the basics, and anything in `dart:io`. If a package is not in the
bridge, importing it fails at load with a clear error.

## The entrypoint shape

`build` is a top-level function, synchronous, returning a `Widget`:

```dart
import 'package:flutter/material.dart';

import 'ext_api.dart';

Widget build(BuildContext context) => const MyCard();
```

The host calls it with the `BuildContext` of the screen hosting the
extension, and unwraps the result as a `Widget`. Returning anything else
(a `Future`, `null`) is a load error.

## StatefulWidget and setState

Stateful widgets work as usual:

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('$_count'),
        ElevatedButton(
          onPressed: () => setState(() => _count++),
          child: const Text('Add'),
        ),
      ],
    );
  }
}
```

`State` gives you `widget`, `context`, `mounted`, and `setState`. The
lifecycle callbacks (`initState`, `dispose`, `didUpdateWidget`) are bridged;
use `initState` to kick off async work, and check `mounted` after every
`await` before you `setState`.

## Lists and dynamic UI

`ListView`, collection-`for`, spread, and collection-`if` all work:

```dart
ListView(
  children: [
    for (final item in items)
      ListTile(
        leading: Icon(item.done ? Icons.check_circle : Icons.radio_button_off),
        title: Text(item.title),
      ),
    if (items.isEmpty)
      const Padding(
        padding: EdgeInsets.all(24),
        child: Center(child: Text('Nothing yet.')),
      ),
  ],
)
```

## Text input

`TextField` and `TextEditingController` are bridged. Keep the controller in
your `State`, read `.text` when you need the value:

```dart
final _controller = TextEditingController();

TextField(
  controller: _controller,
  decoration: const InputDecoration(labelText: 'City'),
)

// later:
final city = _controller.text;
```

Do not construct a controller inside `build` — it would be rebuilt on every
frame and lose the user's input.

## Theming

`Theme.of(context)` gives you the host app's colors and text styles, so an
extension looks like part of the app instead of a screenshot of another
app:

```dart
final scheme = Theme.of(context).colorScheme;

Container(
  padding: const EdgeInsets.all(16),
  decoration: BoxDecoration(
    color: scheme.surfaceContainerHighest,
    borderRadius: BorderRadius.circular(12),
  ),
  child: Text('Themed', style: Theme.of(context).textTheme.titleMedium),
)
```

Prefer theme colors over hardcoded `Colors.*` values where the host's light
or dark mode should win.

## Icons

`Icons.*` constants are bridged. Because the AOT compiler cannot prove
which icons an extension will use, the host builds with
`--no-tree-shake-icons`; that is a host cost, not something you do.

## Performance

Interpreted code allocates far more per unit of work than compiled Dart.
Two rules keep an extension smooth:

- No tight `while` loops in `build`. Build the widget tree and return.
- Keep lists bounded: paginate or cap what you render instead of building
  ten thousand `ListTile`s in one frame.

## What to read next

- [State and async](state-and-async.md) for `await`, `Timer`, and `mounted`.
- [The sandbox](sandbox.md) for what the interpreter forbids and why.
