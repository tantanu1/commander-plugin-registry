# commander-plugin-registry

The plugin registry of [Commander](https://github.com/tantanu1/public-commander): a signed static
index that Commander reads in Options > Plugins > Browse registry. No server: CI builds
`index.toml` from `plugins/`, signs it (Ed25519) and publishes it on GitHub Pages:

- index: `https://tantanu1.github.io/commander-plugin-registry/index.toml`
- signature: `https://tantanu1.github.io/commander-plugin-registry/index.toml.sig` (hex, one line per key)

Commander verifies the signature with the public key built into the app before it shows anything.
The official plugins' source code is at [tantanu1/commander-plugins](https://github.com/tantanu1/commander-plugins)
(MIT); their binaries are built by that repo's release CI
([releases](https://github.com/tantanu1/commander-plugins/releases): one zip per plugin per target,
which is what the registry urls point at).

```
plugins/<id>.toml              one file per plugin (schema below)
plugins/<id>.md                its doc (required): what it does, setup, usage, config keys, limitations
.github/workflows/index.yml    PRs: validate. main: build, sign, publish to GitHub Pages
```

**Want to list your plugin?** Open a PR adding `plugins/<id>.toml` and `plugins/<id>.md`
(`official = false`). CI checks the schema, downloads every target and checks size, sha256 and the
zip. Only the owner merges. Community plugins are shown with a "not reviewed" warning.

## Owner setup (once)

Nothing here holds a key yet; do these steps yourself (never let anyone else generate the key).

1. **Repo.** Create `tantanu1/commander-plugin-registry` (public) from this folder.
   Ruleset on `main`: no force push, no deletion. **No "require a pull request" rule**: the
   `sync` workflow pushes its commits straight to `main` (github-actions bot); the protected
   `publish` environment (your approval) is the gate before anything reaches users.
2. **Key pair**, on your own machine, from the Commander repo:
   ```
   cargo run --manifest-path tools/regindex/Cargo.toml -- keygen --out <private folder>
   ```
   It writes `registry-private.key` (hex) and prints the public key (hex + Rust array).
   Never commit the private key (`.gitignore` has `*.key`).
3. **Protected environment.** Settings > Environments > New environment `publish`: required
   reviewer = you, deployment branches = `main` only. Add the environment secret
   `REGISTRY_SIGNING_KEY` = the content of `registry-private.key` (only in this environment):
   ```
   gh secret set REGISTRY_SIGNING_KEY --env publish -R tantanu1/commander-plugin-registry < registry-private.key
   ```
   Then delete the file or keep it offline.
4. **Repo secret and variables** (Settings > Secrets and variables > Actions):
   - secret `SOURCE_TOKEN`: fine-grained token, read-only *Contents* on `tantanu1/commander`
     (regindex lives in the private Commander source): `gh secret set SOURCE_TOKEN -R tantanu1/commander-plugin-registry`;
   - variable `REGISTRY_PUBLIC_KEY` = the public key hex (the publish job verifies the signed
     index with it): `gh variable set REGISTRY_PUBLIC_KEY -R tantanu1/commander-plugin-registry --body <hex>`;
   - variable `COMMANDER_REF` = the Commander tag whose `tools/regindex` CI builds (e.g. `v0.0.32`).
5. **Pages:** Settings > Pages > Build and deployment > Source = **GitHub Actions**.
6. **Commander** (private repo), `core/src/registry.rs`: set
   `DEFAULT_URL = "https://tantanu1.github.io/commander-plugin-registry/index.toml"` and put the
   printed Rust array into one slot of `KEYS` (the other stays all-zero for a later rotation).
   Release. Until then the built-in registry is off ("not configured").
7. **Fill the official entries** once the release the URLs point at exists:
   ```
   cargo run --manifest-path tools/regindex/Cargo.toml -- fill --plugins <this repo>/plugins
   cargo run --manifest-path tools/regindex/Cargo.toml -- check --plugins <this repo>/plugins
   ```
   `fill` downloads every target whose sha256 is the all-zero placeholder, checks the zip and
   writes the real `sha256` and `size` (comments in that file are dropped). `check` must say OK.
   Commit, PR, merge; approve the `publish` run. The first deploy creates the Pages site.

The workflow's actions are pinned to full commit SHAs (checkout v4, rust-toolchain stable,
upload-pages-artifact v3, deploy-pages v4). Update them on purpose (Dependabot/Renovate PRs).

## Plugin file schema (`plugins/<id>.toml`)

```toml
id = "s3"                    # 1-64 of a-z 0-9 - _ ; must equal the file name and the zip folder
name = "Amazon S3"
description = "..."
author = "..."
homepage = "https://..."     # optional, https only
license = "MIT"
official = true              # only with urls under https://github.com/tantanu1/commander-plugins/releases/download/
                             # false = community: Commander warns and asks once more

[[versions]]
version = "0.1.0"            # must equal plugin.toml `version` inside the zip
min_host = "0.0.16"          # oldest Commander that may install it
abi = 1                      # must equal plugin.toml `abi`
yanked = false               # true: never offered; installed copies show "update recommended"

[versions.targets.windows-x86_64]   # <windows|linux|macos>-<arch>
url = "https://..."                 # https only; GitHub release assets recommended
sha256 = "<64 lowercase hex>"
size = 123456                       # bytes, at most 128 MiB
```

Unknown keys are rejected (a typo such as `yank = true` must not silently do nothing).

**Doc:** every plugin needs `plugins/<id>.md` (UTF-8, not blank, at most 64 KiB): what it does,
setup, how to use, config keys, limitations. regindex inlines it into the signed index (`doc`);
Browse registry shows it when a row is clicked, and the install saves it as
`<plugin folder>/README.md` (Options > Plugins > Doc). Never put `doc` in the `.toml`.
One zip may hold several plugins (the official zip holds all of them); Commander installs only
the chosen id (plus the plugin whose library it uses, e.g. ftps -> ftp).

## Automation: new plugin releases are synced (`.github/workflows/sync.yml`)

Every hour (or Actions > sync > Run workflow, optional tag) the `sync` workflow reads the latest
[commander-plugins release](https://github.com/tantanu1/commander-plugins/releases) and runs
`regindex sync`:

- each `<id>-<version>-<target>.zip` whose version is not listed yet is downloaded and checked
  (one plugin, id/version/abi, library, size + digest as GitHub reports them); a `[[versions]]`
  entry with its url/sha256/size per target is appended to `plugins/<id>.toml`;
- `min_host` of a new version: `min_host` in the zip's plugin.toml if set, else the newest listed
  version's, else (new plugin) the release's Commander version. Raise it by hand if a plugin
  update needs a newer Commander;
- existing versions are never changed (installs pin their sha256); nothing new = no commit;
- **new plugin ids** are listed as official, so the hourly run refuses them (the run fails and
  names them). Review, then Actions > sync > Run workflow with `allow_new` ticked: it creates
  `plugins/<id>.toml` (name from its plugin.toml, description = first paragraph of its README,
  author Commander, MIT, official) and `plugins/<id>.md` (its README).

It commits to `main` (github-actions bot) and then runs the `publish` job of `index.yml`, which
waits for your approval as always. The commit job's run summary shows what changed (new plugins
marked **NEW PLUGIN (official=true)**): read it before approving. The publish job publishes
`main`, so an older pending run never deploys over a newer state.

- Several syncs (or pushes) waiting for approval queue up behind each other; approving the newest
  is enough, older ones may be cancelled or rejected.
- The hourly run only looks at the **latest** release. For an older tag, run it by hand with that
  tag.
- Plugin files it touches are rewritten by regindex (comments dropped, like `fill`).
- `vars.COMMANDER_REF` must be a Commander tag whose regindex has `sync` (v0.0.38+).

Instant sync (optional): give the commander-plugins repo a secret `REGISTRY_SYNC_TOKEN`
(fine-grained token, this repo only, *Actions: read and write*, nothing else); its release
workflow then starts this repo's `sync` for the new tag right after publishing. Without it the
hourly run picks the release up.

## Managing

- **Add / update a plugin:** PR editing `plugins/<id>.toml` (new `[[versions]]` entry, highest
  version wins). CI `validate` downloads every target and checks size, sha256 and the zip.
  A changed release asset fails CI and fails the install in Commander (sha256 is pinned).
- **Official plugin updates:** a plugin code change bumps the plugin's `version` in its
  `plugin.toml` (Commander repo); the next commander-plugins release (tag `vX.Y.Z` = Commander
  version) builds `<id>-<version>-<target>.zip`. `sync` adds the `[[versions]]` entry (see Automation); by hand: add one pointing at those
  zips (`https://github.com/tantanu1/commander-plugins/releases/download/vX.Y.Z/<id>-<version>-<target>.zip`)
  and run `regindex fill`. Every url must be a zip with ONLY that plugin (plus the plugin holding
  its library: ftps -> ftp); `regindex check` refuses bundles like `commander-plugins-*.zip`.
  `vars.COMMANDER_REF` must be a Commander tag whose regindex knows this url prefix (v0.0.33+).
- **Yank:** set `yanked = true` on the version; the next index stops offering it.
- **Key rotation:** `regindex keygen` a new key; ship its public key in the free `KEYS` slot in a
  Commander release; once users have that release, swap `REGISTRY_SIGNING_KEY` (and
  `REGISTRY_PUBLIC_KEY`). During the overlap `regindex build --key old --key2 new` writes both
  signatures and either key verifies.
- **Company registry:** the same tooling with your own key; users add to `config.toml`:
  ```toml
  [[registries]]
  url = "https://plugins.example.com/index.toml"
  public_key = "<64 hex>"
  ```

## Security notes

- The PR job runs on `pull_request_target` (fork PRs get no secrets otherwise, and the tool source
  is private) but executes nothing from the PR: the workflow and regindex come from the base
  branch / a pinned Commander tag, the PR checkout is only read as data. Do not add steps that run
  scripts or builds from the `pr/` checkout.
- The signing key is only in the `publish` environment, which needs your approval per run.
