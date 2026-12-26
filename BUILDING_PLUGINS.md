# Building Runecall Plugins

A self-contained reference for building, testing, and publishing **Runecall** plugins. Written so both human developers and AI coding agents can create working plugins from scratch without reading the Runecall host codebase.

> **Quick Start:** Want a ready-to-clone starter with a 4-platform GitHub Actions release workflow (`windows-x86_64`, `windows-aarch64`, `linux-x86_64`, `linux-aarch64`)? Use **[Runecall-Plugin-Template](https://github.com/nerhZ/Runecall-Plugin-Template)**.

---

## 1. Architecture

Runecall plugins are standalone native executables (typically Rust) that communicate with Runecall over **stdio using newline-delimited JSON-RPC 2.0**.

- **Zero UI code in plugins:** Plugins emit declarative UI trees (`ListView`, `GridView`, `DetailView`, `FormView`, `StatusBar`, `Toast`). Runecall renders them natively with the user's active theme, smooth animations, keyboard navigation, and focus management.
- **Host-enforced permissions:** Plugins cannot touch arbitrary network hosts, OS secrets, or files unless declared in `plugin.toml` and routed through Runecall's host services.
- **Clean stdout contract:** Never write logs to `stdout` (that is the JSON-RPC transport). Write all diagnostic logging to `stderr`.
- **Standalone repos:** Each plugin lives in its own repository (for example, `Runecall-Spotify`, `Runecall-Steam`) and is installed via **Settings -> Plugins -> Marketplace** (backed by `index.json` in this repo) or loaded locally via **Settings -> Plugins -> Dev Folders**.

---

## 2. Project Layout

```text
runecall-my-plugin/
  Cargo.toml
  plugin.toml
  README.md
  assets/
    icon.svg          # Optional 24x24 monochrome SVG or PNG plugin icon
  src/
    main.rs
```

### `Cargo.toml`

```toml
[package]
name = "runecall-my-plugin"
version = "0.1.0"
edition = "2024"

[dependencies]
runecall-plugin-sdk = { git = "https://github.com/nerhZ/Runecall.git", tag = "v0.14.0" }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

During local development alongside a checkout of `rune-command`, you can temporarily use a path dependency:

```toml
runecall-plugin-sdk = { path = "../rune-command/crates/runecall-plugin-sdk" }
```

---

## 3. Manifest (`plugin.toml`)

Every plugin ships a `plugin.toml` at its root directory (or inside a single top-level wrapper directory in a release `.zip`).

```toml
id = "my-plugin"
name = "My Plugin"
version = "0.1.0"
protocol = 1
description = "Search and interact with Example Service."
author = "Your Name"
homepage = "https://github.com/you/runecall-my-plugin"
icon = "assets/icon.svg"

[executable]
windows = "runecall-my-plugin.exe"
linux = "runecall-my-plugin"

[[commands]]
id = "browse"
title = "My Plugin"
subtitle = "Browse items from Example Service"
mode = "view"
keyword = "mp"
keywords = ["example", "search"]
placeholder = "Search items..."
default_hotkey = "Alt+M"

[[commands]]
id = "quick-action"
title = "Run Quick Action"
subtitle = "Perform a background action with no UI"
mode = "no-view"
keywords = ["quick"]

[[commands]]
id = "sync"
title = "Sync Library"
subtitle = "Populate Runecall root search index"
mode = "index"

[[preferences]]
key = "api_token"
title = "API Token"
description = "Personal access token for Example Service."
kind = "password"
required = false
secret = true

[[preferences]]
key = "region"
title = "Region"
kind = "dropdown"
default = "us"
options = [
  { value = "us", label = "United States" },
  { value = "eu", label = "Europe" },
]

[permissions]
network = ["api.example.com"]
fs_read = []
registry_read = []
clipboard = true
open_uri = ["https"]

# Optional OAuth 2.0 PKCE configuration (handled securely by Runecall)
# [permissions.oauth.example]
# authorize_url = "https://example.com/oauth/authorize"
# token_url = "https://example.com/oauth/token"
# scopes = ["read"]
# pkce = true
```

### Command Modes

| Mode | Purpose |
|---|---|
| `view` | Opens an interactive UI view (`ListView`, `GridView`, `DetailView`, or `FormView`). Appears in **Tools & Views** on the idle dashboard with its keyword pill. |
| `no-view` | Runs immediately and returns a toast / clipboard / URI outcome without pushing a view. |
| `index` | Returns `IndexEntry` items that Runecall indexes directly into root search (zero-latency lookup without spawning the plugin until activated). |

### Keywords & Default Hotkeys

- `keyword`: lowercase ASCII slug (1 to 16 chars). Typing `<keyword> <space>` jumps straight into the plugin view with any trailing text passed as `CommandOpenParams.query`. Users can customize or clear this in **Settings -> Plugins**.
- `default_hotkey`: optional global summon chord (for example `"Alt+S"`). Users can rebind or clear it in **Settings -> Plugins** or **Settings -> Hotkeys**.

---

## 4. Minimal Plugin (`src/main.rs`)

```rust
use runecall_plugin_sdk::proto::plugin::{
    ActionInvokedParams, CommandOpenParams, InitParams, InitResult,
};
use runecall_plugin_sdk::proto::ui::{
    Action, ActionPanel, ActionSection, IconRef, ListItem, ListSection, ListView, RenderFrame,
    Toast,
};
use runecall_plugin_sdk::{HostClient, Plugin, SdkError, run_stdio};
use serde_json::json;

#[derive(Default)]
struct MyPlugin;

impl Plugin for MyPlugin {
    fn initialize(
        &mut self,
        _params: InitParams,
        _host: &mut HostClient<'_>,
    ) -> Result<InitResult, SdkError> {
        Ok(InitResult::default())
    }

    fn open_command(
        &mut self,
        params: CommandOpenParams,
        _host: &mut HostClient<'_>,
    ) -> Result<RenderFrame, SdkError> {
        let items = vec![
            ListItem::new("item-1", "Hello from Runecall")
                .subtitle("Press Enter to copy a greeting")
                .icon(IconRef::named("star"))
                .actions(ActionPanel {
                    sections: vec![ActionSection {
                        title: None,
                        actions: vec![
                            Action::callback("greet", "Say Hello", json!({ "name": "world" }))
                                .icon(IconRef::named("check")),
                        ],
                    }],
                }),
        ];

        let view = ListView::new("root", "My Plugin")
            .placeholder(if params.query.is_empty() {
                "Filter items..."
            } else {
                &params.query
            })
            .client_filtering(true)
            .section(ListSection {
                title: Some("Items".to_string()),
                subtitle: None,
                items,
            });

        Ok(RenderFrame::replace(view))
    }

    fn action_invoked(
        &mut self,
        params: ActionInvokedParams,
        _host: &mut HostClient<'_>,
    ) -> Result<RenderFrame, SdkError> {
        match params.action_id.as_str() {
            "greet" => Ok(RenderFrame::noop().with_toast(Toast::success("Hello!", "Plugin action succeeded."))),
            _ => Ok(RenderFrame::noop()),
        }
    }
}

fn main() {
    let mut plugin = MyPlugin::default();
    if let Err(err) = run_stdio(&mut plugin) {
        eprintln!("runecall-my-plugin: fatal error: {err}");
        std::process::exit(1);
    }
}
```

---

## 5. Declarative UI Reference

### Views (`View`)

- **`ListView`**: Sections of rows with title, subtitle, icon, accessories (tags/text), optional split detail pane (`showing_detail(true)`), optional `filter_dropdown` (rendered as horizontal tabs, navigable with `Tab` / `Shift+Tab`), `client_filtering(bool)`, and `pagination(has_more, cursor)`.
- **`GridView`**: Multi-column cover-art grid (`columns`, `aspect`, `fit: Cover | Contain`) with optional split detail pane and filter tabs.
- **`DetailView`**: Hero image, Markdown content, structured key/value metadata panel, and action panel.
- **`FormView`**: Editable `Text`, `Password`, `TextArea`, `Checkbox`, and `Dropdown` fields with validation errors and inline button actions.

### Navigation Directives (`RenderFrame`)

- `RenderFrame::replace(view)`: Replaces the top view on the stack.
- `RenderFrame::push(view)`: Pushes a new sub-view (pressing `Esc` pops back and emits `nav_popped`).
- `RenderFrame::pop()` / `RenderFrame::pop_to_root()`: Pops back programmatically.
- `RenderFrame::noop()`: Leaves the view stack unchanged (useful for toast/status-bar updates).

### Persistent Header `StatusBar`

Attach a live status bar to the plugin header (great for media players, timers, downloads, or build monitors):

- Set with `frame.with_status_bar(bar)`, clear with `frame.clear_status_bar()`.
- Supports cover icon, title, subtitle, badge, `StatusActivity::Equalizer { active }` or `StatusActivity::Dot { tone }`, progress bar (`progress`, `progress_per_sec`), live timer (`elapsed_secs`, `total_secs`), and up to **8 inline actions** with shortcuts.
- When 2+ actions share the `Alt+` prefix, Runecall groups them into a single clean segmented tray with one shared `Alt` badge and automatic dividers between transport, seek, volume, and mode controls.
- **Auto-refresh on track/timer end:** When `elapsed_secs` ticks past `total_secs + 1s`, Runecall fires a silent one-shot `action_invoked` with `action_id == "__status_bar_elapsed_end"` so your plugin can silently resync looped tracks or automatic transitions.

### Toasts

- `Toast::success(title, message)` auto-dismisses after 3 seconds.
- `Toast::info(title, message)` auto-dismisses after 3 seconds.
- `Toast::error(title, message)` auto-dismisses after 5 seconds.
- `Loading` toasts stay visible until replaced by another frame or toast.

---

## 6. Icons

### Custom Icons

- **Plugin logo:** Set top-level `icon = "assets/icon.svg"` (or `.png`) in `plugin.toml`. A crisp 24x24 monochrome SVG works across all themes.
- **Per-item icons:** Use `IconSource::File("assets/...")`, `IconSource::Url("https://...")` (cached by Runecall), or `IconSource::Emoji(...)`.

### 42 Built-in Vector SVG Icons (`IconSource::Named`)

Use any of these names (case-insensitive) for crisp, theme-tinted host-rendered icons:

- **General & Actions:** `settings` (`gear`), `folder` (`library`), `terminal` (`shell`), `grid` (`store`), `palette` (`theme`), `sliders` (`filter`), `keyboard` (`hotkey`), `calculator` (`calc`), `book-open` (`docs`, `guide`), `tags` (`tag`), `activity` (`stats`), `smile` (`emoji`), `clipboard` (`copy`, `paste`), `windows` (`desktop`), `notes` (`document`), `plug` (`plugin`), `search` (`find`), `refresh` (`reload`, `sync`), `plus` (`add`, `new`), `trash` (`delete`, `remove`), `check` (`done`, `ok`), `x` (`close`, `cancel`), `external-link` (`link`, `open`), `heart` (`like`), `star` (`favorite`), `download` (`install`, `save`), `upload` (`share`), `globe` (`web`, `network`), `lock` (`secure`, `key`, `auth`).
- **Media & Playback:** `play` (`resume`), `pause`, `skip-back` (`previous`), `skip-forward` (`next`), `rewind-15` (`seek-back`), `forward-15` (`seek-forward`), `volume-down`, `volume-up`, `volume-mute` (`mute`), `repeat` (`loop`), `repeat-one` (`loop-one`), `repeat-off` (`loop-off`), `shuffle` (`random`), `music` (`track`, `song`, `album`, `artist`, `playlist`).

---

## 7. Host Services (`HostClient`)

All OS and network side effects go through `HostClient` and are checked against `plugin.toml` permissions:

- **HTTP:** `host.http_fetch(...)` (only hosts listed in `permissions.network`).
- **OAuth 2.0 PKCE:** `host.oauth_authorize(...)`, `host.oauth_token(...)`, `host.oauth_delete(...)` (tokens are encrypted by the OS - DPAPI on Windows, keyring/encrypted store on Linux).
- **Secrets:** `host.secret_get(...)`, `host.secret_set(...)`, `host.secret_delete(...)`.
- **Cache:** `host.cache_get(...)`, `host.cache_set(...)`, `host.cache_delete(...)` (with TTL support).
- **Files:** `host.fs_read(...)` (only inside declared `permissions.fs_read` roots).
- **Root Search Index:** `host.index_replace(entries)` (populate fast root-search callbacks).
- **Actions:** Return `ActionKind::OpenUri`, `ActionKind::CopyText`, `ActionKind::PasteText`, or `ActionKind::Callback`.

---

## 8. Local Development & Testing

1. Build your plugin:
   ```powershell
   cargo build --release
   ```
2. Open Runecall -> type `plugins` -> **Installed** -> **Dev Folders** -> add your plugin folder (the folder containing `plugin.toml`).
3. If your executable lives in `target\release\my-plugin.exe`, copy it to the path declared in `plugin.toml` or set `[executable] windows = "target/release/my-plugin.exe"` during dev.
4. Click **Reload Plugins** (or **Restart** on the plugin card after rebuilding).
5. Write deterministic end-to-end tests using `runecall_plugin_sdk::run_io` with a fake host over in-memory streams so you can test every view, action, error path, and pagination flow offline.

---

## 9. Packaging & Publishing a Release

1. Build the release binary:
   ```powershell
   cargo build --release
   ```
2. Stage `plugin.toml`, `assets/` (if any), and your `.exe` matching `[executable]` inside a clean folder.
3. Zip it:
   ```powershell
   Compress-Archive -Path staging\* -DestinationPath my-plugin-windows-x86_64.zip -Force
   ```
4. Compute SHA-256:
   ```powershell
   (Get-FileHash my-plugin-windows-x86_64.zip -Algorithm SHA256).Hash.ToLower()
   ```
5. Create a tagged GitHub Release (`v0.1.0`) on your plugin repo and attach the `.zip`.
6. Open a PR to [`Runecall-Plugins`](https://github.com/nerhZ/Runecall-Plugins) updating `index.json` with the release URL, `sha256`, `version`, and `permissions`. Contributors do **not** need `minisign` and should not include `index.json.minisig` - the registry maintainer signs `index.json` on merge, which transitively protects every pinned `sha256`.

---

## 10. Checklist for AI Agents Building a Plugin

When asked to build a Runecall plugin, make sure to:

- [ ] Keep `stdout` strictly for JSON-RPC (all logs to `stderr`).
- [ ] Declare minimal required permissions in `plugin.toml` (exact network hostnames, exact URI schemes).
- [ ] Keep `manifest.version` and `Cargo.toml` version in sync with the `index.json` entry.
- [ ] Never hardcode secrets or require users to edit `.toml` files manually - use `FormView` or plugin `preferences`.
- [ ] Handle offline errors and `401` / expired tokens gracefully without deleting valid tokens on transient network errors.
- [ ] Use `IconSource::Named(...)` from the 42 built-in SVGs or bundle a clean 24x24 monochrome SVG in `assets/`.
- [ ] Add `run_io` end-to-end tests, plus `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --quiet`, and `cargo build --release`.
- [ ] Never use em dashes (U+2014) in UI copy, docs, or comments - use a plain hyphen (`-`).
