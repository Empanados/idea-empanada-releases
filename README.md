# Idea Empanada — Releases

Central release repository for all audio plugins by **Idea Empanada** studio.  
Hosts public installers, release notes, documentation, and per-plugin auto-update manifests for Max for Live and native (VST3 / AU / CLAP / Standalone) plugins.

---

## Plugins

| Plugin | Formats | Documentation | Update Manifest | Downloads |
|---|---|---|---|---|
| **Groove Sprout** | M4L, VST3, AU, CLAP, Standalone | [Guide & Install](./groove-sprout/README.md) | [`groove-sprout/m4l-latest.json`](./groove-sprout/m4l-latest.json) | [Releases](https://github.com/Empanados/idea-empanada-releases/releases) |

---

## Repository Structure

Each plugin lives in its own `<plugin-slug>/` directory so multiple plugins, formats, and versions scale independently without collisions:

```text
idea-empanada-releases/
├── README.md                    # Studio index & conventions
├── groove-sprout/
│   ├── README.md                # Groove Sprout docs & install instructions
│   └── m4l-latest.json          # Groove Sprout M4L update manifest
├── <plugin-slug>/
│   ├── README.md                # Plugin docs & install instructions
│   └── m4l-latest.json          # Plugin M4L update manifest (and/or vst-latest.json)
└── m4l-latest.json              # Legacy root alias for Groove Sprout M4L (<= 1.1.33)
```

---

## Release & Update Conventions

- **Max for Live update manifests:**  
  `https://raw.githubusercontent.com/Empanados/idea-empanada-releases/main/<plugin-slug>/m4l-latest.json`
  ```json
  {
    "version": "1.0.0",
    "download_url": "https://ideaempanada.gumroad.com/l/<product>",
    "notes": "Short release summary."
  }
  ```
- **GitHub Releases (installers & binaries):**  
  Publish under per-plugin tags (e.g. `groove-sprout-vX.Y.Z`, `<plugin-slug>-vX.Y.Z`) on the **[Releases](https://github.com/Empanados/idea-empanada-releases/releases)** page.
- **Adding a new plugin:**  
  1. Create `<plugin-slug>/README.md` and `<plugin-slug>/m4l-latest.json` (and/or native manifest).
  2. Add a row to the **Plugins** table above.
