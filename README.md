# AryaCode Plugin Index

`index.json` in this repository is a format-1 plugin index source for AryaCode / DeepSeek Harness (DSH). It lists the KonnectSuite and AryaCode plugins, one entry per plugin, with each entry pinned to the exact Git commit and DSH compatibility range of its latest release.

## Use it as an index source

1. Open AryaCode and go to **Plugins -> Discover**.
2. Press **Add index source** (later: the index menu -> **Manage index sources...**).
3. Enter one of these addresses:

```text
https://cdn.jsdelivr.net/gh/KonnectSuite/arya-plugin-index@main/index.json
```

or the Git form:

```text
git+https://github.com/KonnectSuite/arya-plugin-index.git
```

4. Discover lists the plugins. Open one and press **Install**.

The jsDelivr address is cached by the CDN for a short time after an update. The Git form always reads the latest commit on the default branch.

## Plugins

| Package | Title | Version |
| --- | --- | --- |
| `@aryacode/dsh-plugin-arya-computer-use` | Arya Computer Use | 3.3.0 |
| `@aryacode/dsh-arya-prompt-improver` | Prompt Improver | 1.1.0 |
| `@aryacode/dsh-arya-work-hub` | FrommConnect Hub | 0.4.2 |
| `@aryacode/dsh-aryacode-polish` | AryaCode Polish | 0.122.1 |
| `@aryacode/dsh-cadcraft` | CadCraft | 0.0.4 |
| `@aryacode/dsh-engineering` | AryaCode Engineering | 0.114.1 |
| `@aryacode/dsh-arya-image-gen` | Arya Image Gen | 0.20.4 |
| `@aryacode/dsh-arya-frommskills` | Fromm Business Skills | 0.5.1 |

Every entry uses `source: { "type": "git", "url": "https://github.com/KonnectSuite/<repo>", "commit": "<40-character sha>" }`, and every `engines.dsh` range admits both `0.3.0-rc.2` and the current `0.4.0-rc.2`.

`@aryacode/dsh-arya-market` is retired and is not listed.

## Entry format

- Top level: `format: 1`, `title`, optional `description` and `metadata`.
- Per plugin: `name` (npm package name), `title`, `description`, `author`, `homepage`, `repository` object `{ "url": ... }`, `metadata.keywords`, and a non-empty `versions` array.
- Per version: exact `version`, integer `publishTimestamp` (Unix seconds), `source` (`git` with `url` and `commit`, or `npm`), and `engines.dsh` (a semver range).

The file is validated with the harness's own `parseMarketIndex` from `packages/util/plugin-market-index` in the AryaCode tree.

## Updating the index

1. Release the plugin: bump its version, commit, and tag.
2. In `index.json`, add or update that plugin's version entry with the new `version`, `publishTimestamp` and release `commit`.
3. Re-run the validator before committing.

## License

MIT
