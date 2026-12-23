# Publishing

Extensions are published as GitHub Releases in public repos. No server, no
app-store review: you package the bundle, attach the files to a release,
and users add your repo in the marketplace.

## Package the bundle

From a checkout of the app repo:

```bash
dart run tool/extension_cli.dart package my_extension
```

This writes `build/extensions/<id>@<version>/` containing:

- `manifest.json`
- the source files, with `/` in their bundle path encoded as `__` in the
  asset name (`lib/main.dart` -> `lib__main.dart`, `lib/ext_api.dart` ->
  `lib__ext_api.dart`)

`package` runs the same structural checks as `validate` first; a bundle
that fails validation is not packaged.

## Create the release

In your public repo:

1. Tag the release `<id>@<version>`, e.g. `com.example.weather@1.0.0`. The
   tag must agree with the manifest's id and version; the marketplace
   refuses a release whose tag disagrees.
2. Attach `manifest.json` and the encoded source files as release assets.
3. Write release notes. They are shown in the marketplace listing.

## Users install it

A user adds your repo in **Settings → Extensions → Marketplace → Add repo**
as `owner/name` or as a full GitHub link. The marketplace lists the repo's
releases that carry a valid `manifest.json`, shows the version, publisher,
and permissions, and installs on confirmation.

They can also open a direct link:

```
https://github.com/owner/name
buckme://extension?repo=owner/name
buckme://extension?url=https://github.com/owner/name
buckme://extension/owner/name
```

If the repo publishes one extension, the marketplace offers to install it.
If it publishes several, add `&id=<extension-id>` to pick one.

## Updating

Bump `version` in the manifest, re-package, and cut a new release with the
new tag. Users see the update in the marketplace; installing the same id
replaces the record and keeps their permission revocations (they are keyed
by id, not version).

## What a release must have

| Requirement | Why |
| --- | --- |
| Public repo | The marketplace fetches it without auth. |
| Tag `<id>@<version>` | The listing is keyed on the tag; a mismatch is hidden. |
| `manifest.json` asset | The manifest is the contract; without it the release is not listed. |
| Source assets with `__`-encoded names | The host decodes the names back to bundle paths. |
| Valid manifest + entrypoint | Same rules as a local install. |

## What is deliberately absent

- **No code signing, no hash matching.** Extensions are trusted source
  code. The user chooses the repo; the permission grants still apply after
  install.
- **No review.** Nothing checks your extension's behavior beyond the
  manifest validation and the interpreter sandbox. The sandbox is the
  enforcement, not the review.
- **No server.** The marketplace is a GitHub client. If your repo is
  private, the marketplace cannot list it.

## The registry repo

`bytarchlabs/buckme-extensions` is the example registry: it shows the
release layout, the asset naming, and a working `manifest.json`. Copy its
shape when in doubt.
