# Bundled plugin: Flexplorer 5.3.0

Snapshot of the Obsidian community plugin **Flexplorer** by [kh4f](https://github.com/kh4f)
(MIT license, see `LICENSE`), bundled so the scaffold can pre-install it into the target
vault's `.obsidian/plugins/flexplorer/` folder (see `SKILL.md`, "Install the Flexplorer
plugin").

Why: Obsidian's core file explorer always lists folders above files, so the visible order
does not match the alphabetical document order of the scaffold. Flexplorer shows the true
order and lets users reorder files per drag & drop — the ordering mechanism the Obsitex
app recommends.

- Source: https://github.com/kh4f/flexplorer/releases/tag/5.3.0 (2026-12-25)
- SHA256 (verified at download against the digests of the release, 2026-12-25):
  - `main.js` — `2d3f579581e68aa25ca9a9da9965e7ebf0ff519ee0e02e45529710dd5d5be869`
  - `manifest.json` — `a4f263f6c787bed855aa7a5daaeb0a25d188a688312331a2f05fe644e53f9f47`
  - `styles.css` — `ce71a7119d6092d967ae91f079d3bf4d19b66ec9b382c1515fdd7cd92f321f9e`

## Why 5.3.0

Until 1.99.17 this folder held 4.0.5. Obsidian 1.16 rebuilt its file explorer, and below 5.1.1
Flexplorer no longer finds it: the sidebar stays alphabetical. Measured on 25.12.2026 on Windows
with the vaults of `tools/vault-builder`: 5.3.0 shows the seeded order in Obsidian 1.16.2 and
1.14.4, 4.0.5 does not in 1.16.2; a vault begun with 4.0.5 keeps its order after the change.
5.3.0 needs Obsidian 1.13 (`minAppVersion`). Obsidian does not enforce that for a plugin already
in the vault: it loads it anyway (measured with a raised `minAppVersion`).

## Why the scaffold also writes a seed `data.json`

Flexplorer ships with `newItemPlacement: "top"` and sorts every folder by its own list, which
starts empty. On its first sync it therefore *prepends* each file
it discovers, so a freshly scaffolded vault shows up **completely reversed** — and because
Flexplorer sorts per folder, the user would have to correct every folder by hand. The skill
therefore seeds the order (see `SKILL.md`, "Seed the Flexplorer order"); the plugin owns the
file from the first Obsidian session onwards.

The pinned version does not need to chase upstream releases: the plugin id is registered
in the official community store, so Obsidian's own plugin manager offers updates once the
user has enabled the plugin. Refresh this snapshot only occasionally (maintenance
contract) or when a newer version is required for compatibility.
