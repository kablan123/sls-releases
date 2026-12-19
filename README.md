# Stock Label Studio releases

This repository hosts the Windows installers and update files for the Stock Label Studio desktop app.
GitHub Pages serves them over HTTPS, and installed apps read them to find and download updates.

There is no customer release yet. This repository is not a download page.
The app's source code is not here.

## How an update reaches an installed app

```mermaid
flowchart LR
  A["New app version"] --> B["Installer built<br/>and signed"]
  B --> C["Release files added to<br/>this repository"]
  C --> D["GitHub Pages serves<br/>the files over HTTPS"]
  D --> E["Installed app reads<br/>latest.json for its channel"]
  E --> F{"Right channel, newer version,<br/>valid signature, size and SHA-256?"}
  F -- "Yes" --> G["Update installs.<br/>The user's data stays."]
  F -- "No" --> H["Update is refused.<br/>The app keeps working."]
```

## Channels

Each channel is a separate app with its own name, install folder and data. An app reads only its own channel's
manifest and refuses updates from any other channel.

| Channel | Folder | Who it is for | Status |
| --- | --- | --- | --- |
| Release Candidate | `rc/` | Testing before a release. Not a product release. | Versions 0.1.2 and 0.1.3 published |
| Stable | `stable/` | Customers | Not published yet |

A Release Candidate app installs next to the Stable app and never touches its data.

## Folder layout

```text
<channel>/latest.json            update manifest: the newest version of that channel
<channel>/<version>/
  <installer>.exe                Windows installer
  <installer>.exe.sig            updater signature for that installer
  release.json                   release record
```

### Update manifest (`latest.json`)

| Field | Meaning |
| --- | --- |
| `version` | Newest version on this channel |
| `notes` | Short release notes |
| `pub_date` | When the version was published (UTC) |
| `channel`, `identifier` | The channel and app identity this update is for |
| `platforms.windows-x86_64-nsis` | Installer `url`, updater `signature`, `size` in bytes and `sha256` |

### Release record (`release.json`)

| Field | Meaning |
| --- | --- |
| `version`, `channel`, `identifier` | Which release this is |
| `sourceCommit` | The source commit the installer was built from |
| `installer`, `bytes`, `sha256` | The installer file name, size and SHA-256 |
| `stagedAt` | When the release files were prepared (UTC) |

## Update safety

Updates are signed, and the app checks each one before it installs. If a check fails, nothing is installed and the
app keeps working. A published version is never replaced: a problem is fixed by publishing a higher version.
