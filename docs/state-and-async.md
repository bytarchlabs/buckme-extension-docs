# State and async

Extensions run interpreted, but async works: `Future`, `await`, `Timer`,
`async`/`await` in methods and callbacks, and `Future.delayed` all behave
like normal Dart. The differences are in how the host calls your code, and
in one rule about `mounted`.

## The entrypoint is synchronous

The host calls `build(BuildContext context)` and expects a `Widget` back,
now. Start async work from callbacks and lifecycle methods, not from
`build`:

```dart
class _WeatherCardState extends State<WeatherCard> {
  String _temp = '';

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final raw = await hostFetch('https://api.example.com/weather');
    final data = hostJsonDecode(raw) as Map<String, dynamic>;
    if (!mounted) return;
    setState(() => _temp = '${data['temp']}°');
  }

  @override
  Widget build(BuildContext context) {
    return Text(_temp.isEmpty ? 'Loading…' : _temp);
  }
}
```

Returning a `Future` from `build` is a load error. A `build` that kicks off
async work and returns a loading widget is the correct shape.

## `mounted` after every await

The user can close the extension screen while your `Future` is in flight.
`setState` on a disposed `State` throws, so check `mounted` after every
`await` before touching the widget:

```dart
Future<void> _load() async {
  final raw = await hostFetch(url);
  if (!mounted) return;           // the screen may be gone
  setState(() => _data = raw);
}
```

The same applies inside callbacks (`onPressed`) that await.

## Host calls are async

`hostFetch`, `hostStorageSet`, `hostStorageGet`, and `hostNotify` return
`Future`s. `await` them:

```dart
await hostStorageSet('last', 'value');
final saved = await hostStorageGet('last');
```

The profile getters (`hostUserName`, `hostCheckingBalance`, ...) and
`hostRecentTransactions` are synchronous: they read the host's in-memory
state and return directly. They still check the permission first.

## Timers

`Timer` and `Timer.periodic` work. Cancel them in `dispose` so a timer does
not outlive the extension screen:

```dart
Timer? _ticker;

@override
void initState() {
  super.initState();
  _ticker = Timer.periodic(const Duration(seconds: 1), (_) {
    if (!mounted) return;
    setState(() => _seconds++);
  });
}

@override
void dispose() {
  _ticker?.cancel();
  super.dispose();
}
```

## Errors

An exception inside `build` (or a `Future` that fails before you catch it)
is caught by the host: the extension screen shows an error card, the raw
error goes to your extension's log, and the host app keeps running. You can
also log your own lines with `hostLog('...')`, which shows up in the same
log in the extension manager.

Catch what you can handle (`try`/`catch` around the fetch is normal), and
let the rest hit the host's net.

## What not to do

- **Do not `await` in `build`.** It cannot be async; start work elsewhere.
- **Do not loop forever.** A `while (true)` with no `await` inside blocks
  the interpreter and the host frame. Timers and Futures are the tools for
  repeated work.
- **Do not construct controllers in `build`.** They are rebuilt every frame.
  Keep them in `State` fields.
- **Do not call `setState` after `dispose`.** Check `mounted`.

## What to read next

- [Widgets and UI](widgets.md) for the bridged widget surface.
- [The sandbox](sandbox.md) for what the interpreter forbids and why.
