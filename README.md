![Tiny Rogues](./assets/hero.svg)

### [**📘 Tiny Rogues (v3.2.7) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# `tiny-rogues-mod` — Tiny Rogues — Client Plugin & Configuration Pack (v3.2.7 · Windows 10/11 x64)

Modular client extension and configuration loader for **Tiny Rogues** (`v3.2.7`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`tiny-rogues-mod-v3.2.7-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./config/tiny_rogues_mod.json`)

```json
{
  "package": "tiny-rogues-mod",
  "target": "Tiny Rogues",
  "version": "v3.2.7",
  "build_salt": "0xC581EE",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
tiny-rogues-mod/
├── config/
│   └── tiny_rogues_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── tiny_rogues_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`Tiny Rogues` v3.2.7)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./config/`).

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `tiny-rogues-mod-v3.2.7-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Tiny Rogues` (`tiny-rogues-mod`) |
| **Version** | `v3.2.7` (Build `0xC581EE`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `tiny-rogues-mod-v3.2.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `6f28cf5e639625261e62de88...` |
| **License** | `MIT` |

---

## Visual Preview & Active Controls (`v3.2.7`)

![Tiny Rogues Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`tiny rogues` · `tiny rogues mod` · `tiny rogues v3.2.7` · `tiny rogues windows 11` · `tiny rogues x64` · `tiny rogues download` · `tiny rogues github` · `tiny rogues 2026` · `tiny rogues portable` · `tiny rogues setup` · `tiny rogues config` · `tiny rogues release`
