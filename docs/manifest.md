# The manifest

`manifest.json` sits at the root of the bundle. It is the security contract:
the host reads it at install, shows its permissions to the user, and holds
the extension to it at every host-API call afterwards.

```json
{
  "id": "com.example.weather",
  "name": "Weather",
  "version": "1.0.0",
  "description": "A 7-day forecast for Belize City from Open-Meteo.",
  "publisher": "BuckMe Examples",
  "entrypoint": "lib/main.dart",
  "extensionApiVersion": 1,
  "permissions": ["network"]
}
```

## Fields

| Field | Type | Rules |
| --- | --- | --- |
| `id` | string | Reverse-domain, lowercase: `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+$`, max 120 chars. Unique per install. Reinstalling the same id replaces the record (that is the update path). |
| `name` | string | 1-60 chars, shown to the user. |
| `version` | string | `major.minor.patch` (semver without prerelease). |
| `description` | string | 1-300 chars, shown at install. |
| `publisher` | string | 1-80 chars, shown at install. |
| `entrypoint` | string | Relative path like `lib/main.dart`. Must not contain `..`, must not start with `/`. Must exist in the bundle. |
| `extensionApiVersion` | int | Must equal `1`. A future version is rejected (the host cannot interpret it), not downgraded. |
| `permissions` | list | Zero or more names from the table below. An unknown name is an error, never silently ignored. |
| `minimumAppVersion` | string | Optional. Informational: the oldest host app version the extension supports. |

## Permissions

| Name | Unlocks |
| --- | --- |
| `network` | `hostFetch` |
| `notifications` | `hostNotify` |
| `storage` | `hostStorageSet` / `hostStorageGet` |
| `profile` | `hostUserName`, `hostUserHandle`, `hostCheckingBalance`, `hostSavingsBalance` |
| `transactions` | `hostRecentTransactions` |
| `navigation` | reserved for host screens (not yet exposed) |
| `ai` | `hostAiChat` (the user's local chat model) |
| `social` | the community board (`hostCommunity*`) |
| `feed` | the public feed and stories (`hostFeed*`, `hostPost*`, `hostStory*`) |
| `chat` | friends, direct messages and groups (`hostFriends*`, `hostConversations`, `hostMessages`, `hostSendMessage`, `hostGroup*`) — can read conversations and send **as the user** |
| `location` | nearby friends (`hostNearbyFriends`) |

Ask for the smallest set that works. The user sees the list at install and
can revoke any of them later in the extension's details sheet; a revoked
permission is removed from the effective grants even though the manifest
still declares it, and the next host-API call throws
`ExtensionPermissionException`. The host logs that error to the extension's
log, which the user can read in the manager.

## Validation, where it happens

- **At package time**, `dart run tool/extension_cli.dart validate <dir>`
  runs the same structural checks the host applies at install.
- **At install**, the host parses the manifest, checks every field, and
  requires the entrypoint file to exist. A rejected bundle shows the first
  problem found.
- **At load**, the host resolves the entrypoint's relative imports against
  the importing file's folder and rejects imports that leave the bundle
  (absolute paths, `..`, other URI schemes). Only files reachable from the
  entrypoint are interpreted; extra files are stored but not loaded.

## Versioning and updates

- Bump `version` for every release you publish. The marketplace lists
  releases tagged `<id>@<version>` and refuses a release whose tag disagrees
  with its manifest.
- Installing the same id again replaces the installed record: the sources,
  the enabled flag is reset to `true`, and the permission revocations stay
  with the id (they are keyed by extension id, not by version).
- `extensionApiVersion` is how the host tells you the contract changed. A
  build of the host that speaks version `2` will still accept your version
  `1` manifest unless it drops support; the docs will say so.

## What the manifest does not do

- It does not sign or hash the sources. Extensions are trusted source code:
  the user chooses which repos to install, and the permission grants still
  apply after install.
- It does not grant anything by itself. A permission in the manifest is a
  request; the grant happens at install (or when the user restores it after
  revoking), and the host checks it on every call.
