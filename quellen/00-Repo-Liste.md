---
typ: uebersicht
titel: Repo-Liste — die 18 Repos
tags: [quellen, uebersicht, repos]
aliases: [REPOS, Repo-Liste]
---

# Die 18 Repos

Alle Klone liegen unter `repos/` (nicht auf GitHub, siehe `.gitignore`). Stand: 20.12.2026, flache Klone (`--depth 1`). Maschinenlesbar: [COMMITS.txt](COMMITS.txt).

## Standard (11 Repos)

| Klon / Notiz | Repo | Commit | Lizenz | Wofür |
|---|---|---|---|---|
| [`repos/GodotGrass`](../world/Gras.md) · [Notiz](GodotGrass.md) | 2Retr0/GodotGrass | `3785bec` | MIT | Gras mit MultiMesh, Wind, Clumping, Tile-LOD (Godot 4.3) |
| [`repos/GodotOceanWaves`](../world/Ozean.md) · [Notiz](GodotOceanWaves.md) | 2Retr0/GodotOceanWaves | `a171446` | MIT | FFT-Ozean, Schaum, Sprühnebel (Godot 4.3) |
| [`repos/SunshineClouds2`](../world/Wolken.md) · [Notiz](SunshineClouds2.md) | Bonkahe/SunshineClouds2 | `a73a80b` | MIT | Volumetrische Wolken (Godot 4.4+) |
| [`repos/Waterways`](../world/Fluesse.md) · [Notiz](Waterways.md) | Arnklit/Waterways | `cd2e219` | MIT | Flüsse, Flowmap, Schaum, Buoyant |
| [`repos/godot_spatial_gardener`](../world/Streuen.md) · [Notiz](godot_spatial_gardener.md) | dreadpon/godot_spatial_gardener | `77b822f` | MIT | Pflanzen mit dem Pinsel verteilen (Godot 4.2+) |
| [`repos/godot-rapier-physics`](../world/Physik.md) · [Notiz](godot-rapier-physics.md) | appsinacup/godot-rapier-physics | `d65ee51` | MIT | Physik ersetzen, Flüssigkeiten, Determinismus |
| [`repos/MifBlender`](../blender/MifBlender.md) · [Notiz](MifBlender.md) | mifsopo1/MifBlender | `08e091d` | Add-on MIT; Server eigene Lizenz | KI live in Blender (MCP) |
| [`repos/blender-skills`](../blender/Skill-Paket.md) · [Notiz](blender-skills.md) | arjun988/blender-skills | `7b6c2b1` | MIT | 95 Blender-Skills, 175+ Referenzen |
| [`repos/cosmo_tree_gen`](../world/Baeume.md) · [Notiz](cosmo_tree_gen.md) | FrogCosmonaut/cosmo_tree_gen | `33d6dc8` | MIT | Bäume prozedural bauen (Godot 4.6+) |
| [`repos/glsl-studies`](../shaders/GLSL-Studien.md) · [Notiz](glsl-studies.md) | gokayfem/glsl-studies | `fbd8580` | MIT | 653 Shader-Studien + 347 Showcases (1.000 Studien) |
| [`repos/godot-ai`](../godot/Live-Editor.md) · [Notiz](godot-ai.md) | hi-godot/godot-ai | `8e8408d` | MIT | KI live im Godot-Editor (Godot 4.7+) |

## Extras (7 Repos, optional)

Diese Repos sind Zusatzmaterial. Sie werden nur benutzt, wenn die Aufgabe genau dazu passt. Übersicht und Wann-benutzen: [extras/00-Uebersicht.md](../extras/00-Uebersicht.md).

| Klon / Notiz | Repo | Commit | Lizenz | Wofür |
|---|---|---|---|---|
| [`repos/WickedEngine`](../extras/WickedEngine.md) · [Notiz](WickedEngine.md) | turanszkij/WickedEngine | `24ce1c5` | MIT | C++-3D-Engine mit modernem Renderer (DX12/Vulkan/Metal), Editor, Lua |
| [`repos/JoltPhysics`](../extras/JoltPhysics.md) · [Notiz](JoltPhysics.md) | jrouwe/JoltPhysics | `e1e237b` | MIT | C++-Physikbibliothek, Version 5.7.0 |
| [`repos/material-maker`](../extras/Material-Maker.md) · [Notiz](material-maker.md) | RodZill4/material-maker | `8ab66fa` | MIT | Prozedurale Texturen und Materialien am Node-Graphen (App 1.8) |
| [`repos/recastnavigation`](../extras/Recast-Navigation.md) · [Notiz](recastnavigation.md) | recastnavigation/recastnavigation | `9f4ce64` | Zlib | Navmesh-Erzeugung (Recast) und Wegfindung (Detour) in C++ |
| [`repos/ozz-animation`](../extras/ozz-animation.md) · [Notiz](ozz-animation.md) | guillaumeblanc/ozz-animation | `744eb9d` | MIT | C++-Skelettanimation, Version 0.17.0 |
| [`repos/Terrain3D`](../extras/Terrain3D.md) · [Notiz](Terrain3D.md) | TokisanGames/Terrain3D | `ea9067b` | MIT | Terrain-System für Godot 4 (Release 1.1.0: Godot 4.5–4.8+) |
| [`repos/Effekseer`](../extras/Effekseer.md) · [Notiz](Effekseer.md) | effekseer/Effekseer | `b570008` | MIT + Zusatzlizenzen | Partikel-Editor und Runtime |

## Hinweise

- **MifBlender:** Add-on MIT, MCP-Server unter eigener Lizenz (gratis, kein Open Source), Blender-Buch CC BY-NC-ND 4.0. Details in `repos/MifBlender/LICENSE.txt`.
- **Effekseer:** neben MIT gelten `LICENSE_RUNTIME_DIRECTX`, `LICENSE_RUNTIME_VULKAN` und `LICENSE_TOOL`.
- **Terrain3D:** Release 1.1.0 verlangt Godot 4.5–4.8+; `main` (1.2.0-dev) steht auf Godot 4.6. Nicht für Brandung 4.3.
- **Rapier:** API-Features `api-4-4` … `api-4-7`; nicht für Brandung 4.3.
- **glsl-studies:** 653 Studien in 44 Sammlungen plus 347 Showcases = 1.000 animierte Studien (Stand laut README).
- **Quellen und Lizenzen:** [start/Quellen-und-Lizenzen.md](../start/Quellen-und-Lizenzen.md).

## Klon neu holen

```bash
git init repos/<Name>
git -C repos/<Name> remote add origin https://github.com/<Repo>.git
git -C repos/<Name> fetch --depth 1 origin <Commit>
git -C repos/<Name> checkout FETCH_HEAD
```
