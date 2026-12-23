# The host API

Extensions import the API from `package:ext_api/ext_api.dart` (or from a
local `lib/ext_api.dart` stub — both work, and the stub never runs). Every
function checks the extension's granted permissions first; a call without
the grant throws `ExtensionPermissionException`, which the host logs to the
extension's log.

```dart
import 'package:flutter/material.dart';
import 'package:ext_api/ext_api.dart';

Widget build(BuildContext context) {
  return Text('Hello, $hostUserName');
}
```

## Functions

| Function | Permission | What it does |
| --- | --- | --- |
| `hostStorageSet(key, value)` | `storage` | Saves a string under the extension's namespace. Key 1-100 chars, value up to 10 000 chars. |
| `hostStorageGet(key)` | `storage` | Returns the saved string, or `''` when unset. |
| `hostFetch(url)` | `network` | HTTPS GET, returns the response body as a string, capped at 200 KB. Only `https://`, no fragments, 15-second timeout. |
| `hostNotify({required title, required body})` | `notifications` | Shows a local notification. Title is capped at 60 chars, body at 150. |
| `hostUserName` | `profile` | The user's display name (empty when unset). |
| `hostUserHandle` | `profile` | The user's handle without the leading `@`. |
| `hostCheckingBalance` | `profile` | The checking balance. |
| `hostSavingsBalance` | `profile` | The savings balance. |
| `hostRecentTransactions({limit = 20})` | `transactions` | The newest transactions, newest first, `limit` clamped to 1-100. Returns a list of maps with `title`, `amount`, `positive`, `timestamp`. Never the full raw store. |
| `hostLog(message)` | — | Writes a line to the extension's own log ring (200 lines), visible in the extension manager. |
| `hostJsonEncode(value)` | — | `jsonEncode` helper. |
| `hostJsonDecode(source)` | — | `jsonDecode` helper. |
| `hostAiChat(prompt)` | `ai` | Runs the prompt through the user's selected local chat model. 1-4000 chars. Throws when no model is ready or the answer is empty. Nothing leaves the phone. |
| `hostCommunityPosts()` | `social` | The live community posts (not expired, not dismissed), newest first. Maps: `id`, `authorName`, `authorHandle`, `text`, `createdAt`, `announcement`, `mine`. |
| `hostCommunityEvents()` | `social` | The live community events, soonest first. Maps: `id`, `title`, `place`, `startAt`, `note`, `createdByName`, `createdAt`, `mine`. |
| `hostPostCommunityPost(text, {announcement})` | `social` | Writes a post on the community board and broadcasts it to friends. Text up to 600 chars. Returns the created post. |
| `hostPostCommunityEvent({title, startAt, place, note})` | `social` | Posts an event and broadcasts it. `startAt` is ms since epoch, in the future. Returns the created event. |
| `hostRemoveCommunityPost(id)` | `social` | Deletes your own post (broadcast), or hides someone else's locally. |
| `hostRemoveCommunityEvent(id)` | `social` | Cancels your own event (broadcast), or hides someone else's locally. |
| `hostFeedMoments()` | `feed` | The visible public feed (moments from transactions, posts and stories), newest first. Maps: `id`, `kind`, `title`, `body`, `authorName`, `authorHandle`, `amount`, `createdAt`, `mine`. |
| `hostPosts()` | `feed` | The public posts (24h lifetime), newest first. Maps: `id`, `author`, `authorHandle`, `text`, `timestamp`, `image` (base64 JPEG or null), `placeName`, `address`, `mine`. |
| `hostPublishPost(text, {photo})` | `feed` | Publishes a public post. `photo` an optional base64 JPEG (degraded by the host). Returns how many phones it reached directly. |
| `hostDeletePost(id)` | `feed` | Deletes your own post (broadcast), or hides someone else's locally. |
| `hostStories()` | `feed` | The user's own stories (24h lifetime), newest first. Maps: `id`, `placeName`, `address`, `caption`, `timestamp`, `image`, `mine`. |
| `hostPublishStory({placeName, address, lat, lng, caption, photo})` | `feed` | Publishes a story at a place. Returns how many phones it reached directly. |
| `hostDeleteStory(id)` | `feed` | Deletes one of the user's own stories (broadcast). |
| `hostFriends()` | `chat` | The friend list. Maps: `id`, `name`, `username`, `peerId`, `lastSeen`, `pending`. |
| `hostAddFriend(peerId, {name})` | `chat` | Sends a friend invite. Returns true when it was sent. |
| `hostRemoveFriend(peerId)` | `chat` | Removes a friend. |
| `hostNudge(peerId)` | `chat` | Sends a nudge (vibrate/sound). Returns true when sent. |
| `hostConversations()` | `chat` | One map per conversation: `peerId`, `name`, `unread`, `lastText`, `lastTimestamp`, `messages` (list of `id`, `authorName`, `text`, `timestamp`, `mine`, `read`, `attachmentKind`). |
| `hostMessages(peerId)` | `chat` | One conversation's messages, oldest first (same message shape). |
| `hostSendMessage(peerId, text)` | `chat` | Sends a direct message **as the user** (E2E encrypted). Up to 1000 chars. Returns true when handed to the network. |
| `hostGroups()` | `chat` | The group chats. Maps: `id`, `name`, `description`, `memberPeerIds`, `adminPeerIds`, `createdBy`, `createdAt`. |
| `hostCreateGroup(name, {members, description})` | `chat` | Creates a group and invites the members. Returns the created group. |
| `hostSendGroupMessage(groupId, text)` | `chat` | Sends a message to a group **as the user**. Returns true when handed to the network. |
| `hostLeaveGroup(groupId)` | `chat` | Leaves a group. |
| `hostNearbyFriends()` | `location` | Friends seen in the last 30s, newest first. Maps: `peerId`, `name`, `username`, `seenAt`. |

## The stub file

Keep a local copy of the contract at `lib/ext_api.dart` so the extension
analyzes standalone and imports it relatively (`import 'ext_api.dart';`).
The host replaces that file's content at load with a generated wrapper bound
to your extension id, so the throwing bodies never run.

The stub (copy the signatures you use):

```dart
// Host API for BuckMe extensions.
//
// The real implementations are provided by the host at runtime (they are
// registered as native functions under this library URI); this stub exists
// so the extension's Dart file can be analyzed and edited standalone. It is
// never the code that runs.

Future<void> hostStorageSet(String key, String value) =>
    throw UnimplementedError();
Future<String> hostStorageGet(String key) => throw UnimplementedError();
Future<String> hostFetch(String url) => throw UnimplementedError();
Future<void> hostNotify({required String title, required String body}) =>
    throw UnimplementedError();
String get hostUserName => throw UnimplementedError();
String get hostUserHandle => throw UnimplementedError();
double get hostCheckingBalance => throw UnimplementedError();
double get hostSavingsBalance => throw UnimplementedError();
List<Map<String, dynamic>> hostRecentTransactions({int limit = 20}) =>
    throw UnimplementedError();
void hostLog(String message) => throw UnimplementedError();
String hostJsonEncode(Object value) => throw UnimplementedError();
dynamic hostJsonDecode(String source) => throw UnimplementedError();
Future<String> hostAiChat(String prompt) => throw UnimplementedError();
// ... plus the social / feed / chat / location functions from the table
// above. The full contract is in the examples' lib/ext_api.dart, e.g.
// examples/community_extension/lib/ext_api.dart in the BuckMe repo.
```

## Storage is namespaced

`hostStorageSet('key', 'value')` stores under
`ext_storage_<extensionId>.key`. Two extensions can never read each other's
data, and neither can read the host's own preferences. There is no delete;
overwrite with an empty string to clear a key.

## Network rules

`hostFetch` is deliberately narrow:

- Only `https://` URLs with a non-empty host. `http://`, other schemes, and
  URLs with a fragment are refused before any request is made.
- GET only, no headers, 15-second timeout.
- The body is capped at 200 KB; a longer response is truncated.

It is for fetching public JSON (a weather API, a public feed), not for
talking to a service that needs auth headers or POST.

## Notifications

`hostNotify` shows a local notification. It does not require the app to be
open, but it is a notification, not a dialog: the user sees it in the shade.
Use it for things that outlive the extension screen (a timer finished, a
fetch completed in the background), not for errors the user is looking at.

## What is deliberately absent

- **No file access.** Storage is key-value strings, not files.
- **No database access.** The host's SQLite is not reachable.
- **No contacts, no camera, no location.** Nothing outside the table above
  is reachable at all, regardless of what the manifest asks for.
- **No navigation yet.** The `navigation` permission is reserved; there is
  no `hostNavigate` function to call.
