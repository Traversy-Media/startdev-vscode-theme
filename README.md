# start.dev — VS Code theme (v0, local-only)

Personal-use color theme that matches the in-browser editor on start.dev. v0 is local-only: no publisher, no marketplace, no CI. See `Projects/StartDev/VSCode Theme/SPEC.md` in the vault for the full spec and the v1 publish path.

## Install (local)

Two workflows.

### A) Extension Development Host — for tuning colors

From this folder:

```bash
code .
```

Then `F5` (Run → Start Debugging). A sandbox window labelled **[Extension Development Host]** opens with the theme loaded. In that window: `Ctrl+K Ctrl+T` → pick **start.dev**. Edits to `themes/start-dev-dark.json` reload automatically.

### B) Symlink into the extensions folder — for daily use

```bash
# VS Code
ln -s /mnt/storage/Code/startdev-theme ~/.vscode/extensions/startdev-theme-0.1.0

# Cursor (same theme, separate extensions folder)
ln -s /mnt/storage/Code/startdev-theme ~/.cursor/extensions/startdev-theme-0.1.0
```

Then `Ctrl+Shift+P` → **Developer: Reload Window** → `Ctrl+K Ctrl+T` → **start.dev**.

## Re-sync from start.dev source

The theme JSON was hand-extracted from `~/Code/startdev/packages/workspace/src/lib/one-dark-pro-theme.ts` (the `ONE_DARK_PRO_TREE_THEME` export). To pull updates:

```bash
cd ~/Code/startdev/packages/workspace
bun -e 'import("./src/lib/one-dark-pro-theme.ts").then(m => { const t = m.ONE_DARK_PRO_TREE_THEME; process.stdout.write(JSON.stringify({ name: "start.dev", type: "dark", colors: t.colors, tokenColors: t.tokenColors }, null, 2)); })' \
  > ~/Code/startdev-theme/themes/start-dev-dark.json
```

Reload the Extension Development Host or restart VS Code to see the change.

## What's deferred to v1

- Marketplace publish (VS Code + Open VSX)
- Audit pass on cool-cast neutrals (sidebar / tabs / status bar currently inherit upstream One Dark Pro blue cast)
- Internal constant rename (`ONE_DARK_PRO_*` → `START_DEV_*`)
- Icon, LICENSE, CHANGELOG, marketing README
- Light variant, semantic highlighting block
