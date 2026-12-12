<p align="center"><img src="https://raw.githubusercontent.com/tantanu1/public-commander/main/docs/logo.svg" width="96" alt="Commander logo"></p>

<h1 align="center">Commander plugin registry</h1>

<p align="center">
The signed plugin index behind <b>Options &gt; Plugins &gt; Browse registry</b> in
<a href="https://github.com/tantanu1/public-commander">Commander</a>, the two-panel file manager for Windows, Linux and macOS.
</p>

<p align="center">
<a href="https://github.com/tantanu1/commander-plugin-registry/actions/workflows/index.yml"><img alt="Index build" src="https://img.shields.io/github/actions/workflow/status/tantanu1/commander-plugin-registry/index.yml?branch=main&style=for-the-badge&label=index"></a>
<a href="https://github.com/tantanu1/commander-plugin-registry/tree/main/plugins"><img alt="Plugins listed" src="https://img.shields.io/github/directory-file-count/tantanu1/commander-plugin-registry/plugins?type=file&extension=toml&style=for-the-badge&label=plugins&color=2563C8"></a>
<img alt="Signed with Ed25519" src="https://img.shields.io/badge/signed-Ed25519-57AB5A?style=for-the-badge">
<img alt="No server: GitHub Pages" src="https://img.shields.io/badge/hosting-GitHub%20Pages-8FA6D6?style=for-the-badge">
</p>

<h3 align="center">
<a href="#plugins">Plugins</a>
&nbsp;·&nbsp; <a href="#how-it-works">How it works</a>
&nbsp;·&nbsp; <a href="#list-your-plugin">List your plugin</a>
&nbsp;·&nbsp; <a href="#plugin-file-schema">Schema</a>
&nbsp;·&nbsp; <a href="#run-your-own-registry">Run your own</a>
</h3>

<p align="center"><img src="https://raw.githubusercontent.com/tantanu1/public-commander/main/docs/screens/plugins-options.png" width="85%" alt="Commander Options > Plugins: installed plugins with Browse registry and Update buttons"></p>

## What this is

A static, signed list of Commander plugins. There is no server and no account: this repo holds
one small file per plugin, CI turns them into a single `index.toml`, signs it and publishes it on
GitHub Pages. Commander downloads the index, checks the signature with a public key built into
the app, and only then shows the list.

| | |
|---|---|
| Index | `https://tantanu1.github.io/commander-plugin-registry/index.toml` |
| Signature | `https://tantanu1.github.io/commander-plugin-registry/index.toml.sig` (Ed25519, hex, one line per key) |
| Official plugin source (MIT) | [tantanu1/commander-plugins](https://github.com/tantanu1/commander-plugins) |
| Official plugin binaries | [commander-plugins releases](https://github.com/tantanu1/commander-plugins/releases): one zip per plugin per target |

**Just want a plugin?** You do not need this repo. In Commander open
**Options > Plugins > Browse registry**, pick a plugin and press Install.

## Plugins

Click a plugin for its full doc (setup, usage, config keys, limitations).

| Plugin | What it does |
|---|---|
| [Amazon S3 / S3-compatible](plugins/s3.md) | S3 buckets (AWS, MinIO, R2, ...) as a drive: `s3://bucket/path` |
| [FTP](plugins/ftp.md) | Browse and copy files on FTP servers like a local folder |
| [FTPS (explicit TLS)](plugins/ftps.md) | FTP over explicit TLS |
| [SFTP](plugins/sftp.md) | SSH file transfer with host key checks |
| [SMB](plugins/smb.md) | SMB 2/3 client (Windows shares, Samba, NAS) for Linux, macOS and Windows |
| [OneDrive](plugins/onedrive.md) | Your OneDrive (personal, work or school) as a drive |
| [VMware VMs](plugins/vmware-vms-disk.md) | Files of running VMware Workstation / Player / Fusion VMs |
| [VMware vCenter](plugins/vcenter.md) | Datastores, VM files and the files inside running VMs on vCenter / ESXi |
| [Proxmox VE](plugins/proxmox.md) | Files inside running VMs and containers, plus ISOs, templates and backups |
| [Docker containers](plugins/docker.md) | Files inside running containers, no volume or copy needed |
| [WSL](plugins/wsl.md) | Files of your WSL Linux distros (Windows only) |
| [Android (ADB)](plugins/adb.md) | Files on connected Android devices through adb |
| [System](plugins/system.md) | Processes, services and installed programs as folders |
| [Windows Registry](plugins/registry.md) | The Registry as folders (keys) and text files (values) (Windows only) |
| [7-Zip archives](plugins/sevenzip.md) | rar, iso, cab, 7z and encrypted archives as folders, through your installed 7-Zip |
| [PDF viewer](plugins/pdfview.md) | PDF pages in the Lister (F3) and quick view (Ctrl+Q) |
| [PdfCraft editor](plugins/pdfcraft.md) | F4 on a PDF opens it in PdfCraft, a free PDF editor |
| [Video preview (libVLC)](plugins/videopreview.md) | Video and audio in the Lister (F3) and quick view (Ctrl+Q) |

The exact list, with every version and download, is the [plugins/](plugins) folder.

## How it works

```mermaid
flowchart LR
    A[Plugin release<br>zip per target] --> B[plugins/&lt;id&gt;.toml<br>url + sha256 + size]
    B --> C[CI: validate<br>downloads and checks every zip]
    C --> D[CI: build index.toml<br>sign with Ed25519]
    D --> E[GitHub Pages]
    E --> F[Commander<br>verifies signature,<br>then sha256 of each download]
```

- **Every download is pinned.** Each version lists its `url`, `sha256` and `size` per target.
  Commander refuses a zip that does not match, so a changed release asset cannot be installed.
- **Published versions never change.** An update is a new `[[versions]]` entry; a bad version is
  marked `yanked` and is no longer offered.
- **Publishing needs a human.** The signing key exists only in a protected CI environment, and the
  repo owner approves every publish.
- **Official vs community.** Plugins built by
  [commander-plugins](https://github.com/tantanu1/commander-plugins) are marked official.
  Everything else is a community plugin: Commander shows a "not reviewed" warning and asks once
  more before installing.

```
plugins/<id>.toml              one file per plugin (schema below)
plugins/<id>.md                its doc: what it does, setup, usage, config keys, limitations
.github/workflows/index.yml    pull requests: validate. main: build, sign, publish to GitHub Pages
.github/workflows/sync.yml     hourly: add new versions from the latest commander-plugins release
```

## List your plugin

Wrote a plugin? ([Plugin developer guide](https://github.com/tantanu1/commander-plugins/blob/main/docs/PLUGIN-DEV.md),
with examples in C, Rust and Python.)

1. Publish a zip per target as an `https` download that never changes (GitHub release assets are
   recommended). The zip holds `<id>/plugin.toml`, the library for that target and `<id>/README.md`.
2. Open a pull request that adds `plugins/<id>.toml` (with `official = false`) and
   `plugins/<id>.md`.
3. CI checks the schema, downloads every target and checks size, sha256 and the zip content.
4. The owner reviews and merges; the next publish makes it show up in Commander.

To ship an update, open a pull request that adds a new `[[versions]]` entry. The highest version
wins.

## Plugin file schema

`plugins/<id>.toml`:

```toml
id = "s3"                    # 1-64 of a-z 0-9 - _ ; must equal the file name and the zip folder
name = "Amazon S3"
description = "..."
author = "..."
homepage = "https://..."     # optional, https only
license = "MIT"
official = false             # true only for plugins released by tantanu1/commander-plugins

[[versions]]
version = "0.1.0"            # must equal plugin.toml `version` inside the zip
min_host = "0.0.16"          # oldest Commander that may install it
abi = 1                      # must equal plugin.toml `abi`
yanked = false               # true: never offered; installed copies show "update recommended"

[versions.targets.windows-x86_64]   # <windows|linux|macos>-<arch>
url = "https://..."                 # https only
sha256 = "<64 lowercase hex>"
size = 123456                       # bytes, at most 128 MiB
```

Unknown keys are rejected, so a typo such as `yank = true` cannot silently do nothing.

`plugins/<id>.md` is required (UTF-8, not blank, at most 64 KiB): what the plugin does, setup,
how to use it, config keys, limitations. It is inlined into the signed index, shown in Browse
registry when a row is clicked, and saved as the plugin's `README.md` on install. Never put
`doc` in the `.toml`.

Each zip holds exactly one plugin, plus the plugin whose library it uses, if any (the `ftps` zip
also holds `ftp`).

## Run your own registry

A company or a team can host a private registry with the same format and its own key. Users add
it to Commander's `config.toml`:

```toml
[[registries]]
url = "https://plugins.example.com/index.toml"
public_key = "<64 hex>"
```

## Security

- The index is signed with Ed25519 and verified in the app before anything is shown.
- The signing key is stored only in the protected `publish` environment; each publish is
  approved by the owner.
- Pull requests are validated without running any code from the pull request: it is only read as
  data.
- Found a problem with a listed plugin or with the registry itself? Please
  [open an issue](https://github.com/tantanu1/commander-plugin-registry/issues).

## Maintaining

Setup, automation, key rotation and the day-to-day steps are in [MAINTAINING.md](MAINTAINING.md).

## Related

- [Commander](https://github.com/tantanu1/public-commander): the app, downloads and docs.
- [commander-plugins](https://github.com/tantanu1/commander-plugins): source of the official
  plugins and the plugin SDK (MIT).
