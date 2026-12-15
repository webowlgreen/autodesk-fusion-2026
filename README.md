<h1 align="center">Autodesk Fusion 2026 - CAD, CAM and CAE Design Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Autodesk Fusion 2026 - parametric modeling, CAM toolpaths, cloud collaboration, simulation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Fusion 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://webowlgreen.github.io/autodesk-fusion-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a new Sketch Palette option to project and constrain geometry directly from imported STEP and IGES bodies.
* Improved CAM toolpath generation speed by roughly 35% for 3D adaptive clearing on large part assemblies.
* Fixed a crash that occurred when saving a design with more than 200 unresolved assembly constraints.
* Removed the legacy Direct Edit dialog and routed all edits through the unified Modify panel.
* Updated the bundled Fusion Team hub sync client to v4.12, resolving file lock conflicts on network drives.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.4.1 | 2026-02-18 | Sketch Palette projection, faster adaptive clearing, assembly crash fix |
| 2026.4 | 2026-01-27 | Unified Modify panel, hub sync v4.12, STEP import stabilization |
| 2026.3.2 | 2025-12-09 | Toolpath preview refresh, constraint solver tuning, UI font fix |
| 2026.3 | 2025-11-04 | Multi-sheet drawing export, mesh-to-BRep conversion, cloud render queue |
| 2026.2 | 2025-09-16 | New Simulation workspace layout, G-code post editor, offline cache fixes |

## Core features

* Parametric 3D modeling with timeline-based feature history and full constraint management.
* Integrated CAM workspace generating 2D, 3D and multi-axis toolpaths with post-processor support.
* Cloud collaboration through Fusion Team hubs, shared project folders and live design review.
* Built-in simulation for static stress, modal, thermal and buckling analysis on part and assembly bodies.
* Freeform and surface modeling tools including T-Spline bodies and patch surfaces.
* Drawing workspace for creating associative 2D manufacturing and detail drawings from 3D designs.
* Data management with distributed version history, branch and merge, and file-level permissions.
* Add-in and API support with Python and C++ scripting for custom commands and automation.

## Migration from previous versions
​
Fusion 2026 introduces a new native file format revision (F3D v14) that stores timeline features and CAM setups in a single structured container. Designs saved in 2026 cannot be opened in 2025 or earlier without exporting to STEP or IGES first. The legacy Direct Edit dialog has been removed and replaced by the Modify panel, and user preferences have moved from the Roaming AppData folder to the new Local AppData location. Existing toolbar customizations are preserved, but any custom keyboard shortcuts mapped to the old Direct Edit command need to be reassigned.

Before upgrading, open Fusion 2025 and export any designs you need to keep accessible in the older version, then use File > Export > Fusion Archive (F3D) to create a local backup. Close Fusion 2025 and confirm the background sync process has finished. Run the 2026 installer from the Autodesk Access client or the downloaded setup executable. On first launch, Fusion 2026 imports your existing preferences automatically from the legacy location; if the import fails, use File > Preferences > Import Settings and point to the backup folder created during the 2025 session. Re-sign in to your Autodesk account to re-authorize hub access.

## FAQ

### Can I open designs created in Fusion 2025 after upgrading?
​
Yes, designs in the 2025 format open and migrate on save to the 2026 format. Once saved, they cannot be reopened in 2025, so keep an exported F3D backup if you still need the older version.

### Where did the Direct Edit command go?
​
Direct Edit has been folded into the Modify panel. Select the face or body, open Modify, and choose Move or Direct Edit from the merged tool set. Existing toolbar icons update automatically after first launch.

### Does CAM toolpath export use the same post-processors?

Post-processors from 2025 continue to work, though the built-in post editor is now accessible from the CAM ribbon. Re-verify custom posts against the 2026 G-code output before production runs.

### Is offline mode still available?

Yes. Set Fusion to offline from the hub menu before disconnecting. Cached designs remain editable, and changes sync when connectivity returns. The sync client has been updated to v4.12 to handle network drive conflicts more reliably.

## Notes

Autodesk and Fusion are trademarks of Autodesk, Inc. This page describes the Windows release of Autodesk Fusion 2026 and is not affiliated with or endorsed by Autodesk. Feature availability may vary by subscription plan and region.

<!-- m:8f7b9b598c -->

