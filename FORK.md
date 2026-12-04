# This fork: what's different from upstream RustCord

This is a personal fork of [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord)
(licence: PolyForm Noncommercial 1.0.0, unchanged; see `LICENSE`).
All credit for RustCord goes to its author. The fork only adds the features below.

> Unofficial, like upstream: third-party Discord clients are against Discord's Terms of
> Service. Use at your own risk.

**See the exact diff:** <https://github.com/VRonGitHub/RustCord/compare/main...4ls4mi:RustCord:main>

## Features added

### 1. Close to tray
- The window's close button, Alt+F4 and the taskbar's *Close* hide RustCord to the
  notification area instead of quitting. Left-click the tray icon to bring it back.
  Quit, Restart and Reset in the tray menu still really exit.
- While "closed" the window is moved off screen and removed from the taskbar and Alt+Tab, but
  it keeps running (a truly hidden window gets no paint messages, which would stall
  notifications and calls).
- **Settings → Windows Settings → Close button should minimize to tray** (on by default).

### 2. In-call tray icon
- While you are in a voice call the tray icon shows a green "connected" dot and the tooltip
  reads *RustCord – in a call*; it goes back to normal when the call ends.

### 3. Start with Windows
- **Settings → Windows Settings → Open RustCord** starts RustCord when you log in
  (a per-user `HKCU\...\Run` entry; no admin rights).
- **Start Minimized** starts it straight into the tray (`--minimized`).

### 4. Arabic / right-to-left
- **SST Arabic font:** if installed (Windows fonts folder or the per-user fonts folder),
  it is used for Arabic script, ahead of Arial. Other text keeps gg sans.
- **RTL message alignment:** plain-text lines whose first strong letter is Arabic or Hebrew
  are right-aligned with a right-to-left base direction (like CSS `unicode-bidi: plaintext`),
  so English words inside or at the end of an Arabic sentence land where they belong.
  Lines that start with English, or that contain mentions, emoji, links or code, keep the
  original left-to-right layout.

### 5. Complete built-in themes
- **Settings -> Themes -> Built-in themes**: one click applies a whole theme, natively:
  every surface and text colour, **the accent on every button, link and highlight** (formerly
  Discord's blurple hard-coded in dozens of places), and the **minimal layout**: rounded panels
  floating a gap apart on the darkest surface, with hairline borders.
- **Midnight Minimal**: near-black neutrals, soft text, one quiet indigo accent (inspired by
  [Midnight](https://betterdiscord.app/themes/midnight)).
- **Mica Minimal**: Windows 11 Fluent greys with a sky-blue accent (inspired by
  [Discord Mica](https://betterdiscord.app/themes/Discord%20Mica); colours and layout only, the translucent
  Mica backdrop is a Windows effect RustCord can't draw).
- **Minimal layout** is also a separate switch, so it can be used with any theme; *Reset* turns it off.
- The same colours are in `themes/*.theme.css` for BetterDiscord / Vencord, or to load by URL/path.
  A unit test checks that each theme fills every colour slot RustCord reads.
- Without a custom theme nothing changes: Discord's look and your Nitro colour theme stay as they were.

### 6. Updates come from this fork
- The built-in updater checks this fork's releases, not upstream's, so an upstream release
  doesn't replace these features.

## Files changed
| File | Change |
|---|---|
| `apps/rustcord/src/tray.rs` | in-call icon, hide/show to tray, start-with-Windows registry helpers |
| `apps/rustcord/src/app.rs` | close interception, tray actions, `--minimized` start |
| `apps/rustcord/src/features.rs` | new prefs: `close_to_tray`, `start_minimized` |
| `apps/rustcord/src/ui/settings.rs` | new *Windows Settings* page |
| `apps/rustcord/src/ui/mod.rs` | title-bar close button hides to tray |
| `apps/rustcord/src/ui/chat.rs` | right-aligned RTL message lines |
| `apps/rustcord/src/style.rs` | SST Arabic font fallback |
| `crates/vendor/epaint/src/text/text_layout.rs` | right-to-left base direction for right-aligned text |
| `apps/rustcord/src/updater.rs` | update source → this fork |
| `themes/*.theme.css`, `crates/rencord/src/theme.rs` | the two themes and a test that they translate fully |
| `apps/rustcord/src/style.rs` | theme accent as a runtime "brand" colour, derived colours, `minimal` flag, translucency and highlight |
| `apps/rustcord/src/ui/mod.rs` | minimal floating-panel layout (configurable gap and radius) |
| `apps/rustcord/src/tray.rs` | also: Mica / Acrylic window backdrop (DWM) |
| `apps/rustcord/src/ui/*.rs`, `camera.rs` | hard-coded blurple replaced by the theme accent |
| `apps/rustcord/src/app.rs`, `ui/settings.rs` | built-in themes and the Minimal layout switch (Settings -> Themes) |

## Install
Download `RustCordSetup-<version>.exe` from the
[Releases](https://github.com/4ls4mi/RustCord/releases) page (check it against the `.sha256`
file). It is not code-signed, so SmartScreen may warn: *More info → Run anyway*.
Updating is running a newer installer; settings and login stay.

## Build
Same as upstream (`build-installer.cmd`, MSVC Rust toolchain, CMake on `PATH`).
