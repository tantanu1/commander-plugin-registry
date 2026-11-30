# Maintaining commander-plugin-registry

TLDR: a signed static index of Commander plugins on GitHub Pages. Bots add versions; the owner
approves every publish.

- **Files:** `plugins/<id>.toml` (metadata + `[[versions]]` with per-target url, sha256, size)
  and `plugins/<id>.md` (the plugin's doc, inlined into the signed index).
- **Never edit a published version** (sha256 pins). Add a new `[[versions]]` entry instead.
- **Automatic updates:** `.github/workflows/sync.yml` runs hourly (or by hand, or when the
  plugins repo dispatches it) on the latest github.com/tantanu1/commander-plugins release:
  it adds missing versions, downloading and checking every zip (size, sha256, exactly one
  plugin per zip). A plugin id it has never seen needs a manual run with `allow_new: true`.
  It commits to `main`, then calls `index.yml` to publish.
- **Publishing:** `index.yml` checks every download again, builds `index.toml`, signs it with
  the key in the protected `publish` environment, verifies the signature and deploys Pages.
  The owner approves each run in the `publish` environment. Review the run summary first:
  new plugins are flagged.
- **Settings:** variables `COMMANDER_REF` (Commander tag whose `tools/regindex` CI builds) and
  `REGISTRY_PUBLIC_KEY`; secrets `SOURCE_TOKEN` (read-only on the Commander source) and
  `REGISTRY_SIGNING_KEY` (only in the `publish` environment). Protect `main` with no force push
  and no deletion only; a "require a pull request" rule would block the sync bot.
- **Manual path:** edit `plugins/*.toml`, then with the Commander source:
  `regindex fill --plugins plugins` (fills placeholder sha256/size) and
  `regindex check --plugins plugins`, then push.
- **Gotcha:** quote YAML step names that contain `: ` (an unquoted one once stopped every run).
- **Commits** use the GitHub no-reply identity, never a personal email.
