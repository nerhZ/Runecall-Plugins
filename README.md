# Runecall Plugins

The official community plugin registry and developer guide for **[Runecall](https://github.com/nerhZ/Runecall)**.

## Installing Plugins

1. Open Runecall and type `plugins` (or open **Settings -> Plugins**).
2. Switch to the **Marketplace** tab.
3. Click **Install** on any plugin, review its requested permissions and SHA-256 checksum, then click **Confirm Install**.

Runecall downloads each plugin directly from its pinned GitHub Release `.zip`, verifies the SHA-256 hash against [`index.json`](./index.json), safely extracts it, and loads it immediately.

## Building Your Own Plugin

**Fastest start:** Use the **[Runecall Plugin Template](https://github.com/nerhZ/Runecall-Plugin-Template)** [![Use this template](https://raw.githubusercontent.com/nerhZ/Runecall-Plugin-Template/main/.github/assets/use-this-template.svg)](https://github.com/nerhZ/Runecall-Plugin-Template/generate) repository to get a working Rust plugin pre-wired with the 4-platform GitHub Actions release workflow (`windows-x86_64`, `windows-aarch64`, `linux-x86_64`, `linux-aarch64`).

Read **[`BUILDING_PLUGINS.md`](./BUILDING_PLUGINS.md)** for the complete, self-contained guide designed for both human developers and AI coding agents. It covers:

- Out-of-process JSON-RPC 2.0 architecture and permission model
- Full `plugin.toml` manifest schema (commands, keywords, hotkeys, preferences, permissions)
- Copy-paste Rust starter using `runecall-plugin-sdk`
- Native UI views (`ListView`, `GridView`, `DetailView`, `FormView`, `StatusBar`)
- All 42 built-in vector SVG icons plus custom SVG/PNG/URL/emoji icons
- Host services (HTTP, OAuth 2.0 PKCE, cache, encrypted secrets, `fs_read`, root search indexing)
- Testing locally via **Settings -> Plugins -> Dev Folders**
- Packaging a release `.zip` and computing its SHA-256 checksum

## Submitting a Plugin to the Marketplace

1. Host your plugin in its own public GitHub repository with a clear `README.md` and license.
2. Publish a tagged GitHub Release (for example `v0.1.0`) containing a platform `.zip` archive with `plugin.toml`, any `assets/`, and your compiled executable at the root or inside a single wrapper folder.
3. Compute the SHA-256 checksum of the `.zip`:
   - Windows (PowerShell): `(Get-FileHash my-plugin-windows-x86_64.zip -Algorithm SHA256).Hash.ToLower()`
   - Linux/macOS: `sha256sum my-plugin-linux-x86_64.zip`
4. Open a pull request adding or updating your entry in [`index.json`](./index.json) (contributors do **not** need `minisign` and should not include `index.json.minisig` in a PR - the registry maintainer signs `index.json` on merge):

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "0.1.0",
  "author": "Your Name",
  "verified": false,
  "description": "One-sentence summary of what your plugin does.",
  "homepage": "https://github.com/you/runecall-my-plugin",
  "icon_url": "https://raw.githubusercontent.com/you/runecall-my-plugin/main/assets/icon.png",
  "default_keyword": "mp",
  "default_hotkey": null,
  "permissions": {
    "network": ["api.example.com"],
    "fs_read": [],
    "registry_read": [],
    "oauth": [],
    "clipboard": false,
    "open_uri": ["https"]
  },
  "artifacts": {
    "windows-x86_64": {
      "url": "https://github.com/you/runecall-my-plugin/releases/download/v0.1.0/my-plugin-windows-x86_64.zip",
      "sha256": "<64 lowercase hex chars>",
      "size_bytes": 1234567
    }
  }
}
```

### Registry Rules

- `id` must be unique (lowercase ASCII slug) and match `plugin.toml`.
- `version` must exactly match `plugin.toml` (Runecall rejects mismatches on install).
- Every artifact URL must use `https://` and point to an immutable tagged release asset.
- Every artifact `sha256` must be exactly 64 hex characters and is verified before any ZIP bytes are parsed.
- Third-party plugin authors do **not** need to install or run `minisign`. You only provide the release `.zip`'s SHA-256 hash in your `index.json` pull request.
- **Maintainer step on merge:** the official `index.json` is signed with a detached `index.json.minisig` (`minisign -Sm index.json -s <key>`) and verified against Runecall's embedded `minisign.pub`. That single signature transitively protects every plugin's pinned `sha256` hash. Custom/local registries work unsigned over HTTPS without granting the `VERIFIED` badge.
- `verified` is reserved for official Runecall plugins maintained by `Runecall / Nerhz` and reviewed submissions.
