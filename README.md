![Hogwarts Legacy](./assets/hero.svg)

### [**⬇ Open Hogwarts Legacy (v2.1.6) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Hogwarts Legacy — Campaign Save Manager & Hotkey Suite (v2.1.6 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Hogwarts Legacy** (`v2.1.6`).

> **⬇ Official Release Package (`v2.1.6`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Hogwarts Legacy` download portal (`hogwarts-legacy-win64-v2.1.6-x64.zip`).

---

## Configuration & Save Modules (`Hogwarts Legacy` v2.1.6)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/hogwarts_legacy_win64.json`)

```json
{
  "package": "hogwarts-legacy-win64",
  "target": "Hogwarts Legacy",
  "version": "v2.1.6",
  "build_salt": "0x26A120",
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
hogwarts-legacy-win64/
├── presets/
│   └── hogwarts_legacy_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── hogwarts_legacy_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `hogwarts-legacy-win64-v2.1.6-x64.zip` (`v2.1.6`)
- **SHA-256 Checksum:** `d88fb92237baa3a322a07dbcf44f913fcbdd5c86ec97a2923f22c5c54548f5fd`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Hogwarts Legacy`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Hogwarts Legacy` (`hogwarts-legacy-win64`) |
| **Version** | `v2.1.6` (Build `0x26A120`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `hogwarts-legacy-win64-v2.1.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `d88fb92237baa3a322a07dbc...` |
| **License** | `Apache-2.0` |

---

## Live Dashboard Preview (`v2.1.6`)

![Hogwarts Legacy Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`hogwarts legacy` · `hogwarts legacy trainer` · `hogwarts legacy v2.1.6` · `hogwarts legacy windows 11` · `hogwarts legacy x64` · `hogwarts legacy download` · `hogwarts legacy github` · `hogwarts legacy 2026` · `hogwarts legacy portable` · `hogwarts legacy setup` · `hogwarts legacy config` · `hogwarts legacy release`
