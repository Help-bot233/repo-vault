---
typ: start
titel: Godot-Versionen
tags: [start, godot, versionen]
---

# Godot-Versionen

**Brandung läuft auf Godot 4.3.** Add-ons und Repos, die neuer sind, werden dort nicht eingebaut — erst in einem passenden Projekt nutzen oder als Export (z. B. GLB) übernehmen.

| Repo | Thema | Godot / Voraussetzung | Für Brandung 4.3? |
|---|---|---|---|
| GodotGrass | [Gras](../world/Gras.md) | Godot 4.3 (Forward+) | Ja, Demoprojekt als Vorlage |
| GodotOceanWaves | [Ozean](../world/Ozean.md) | Godot 4.3 (Forward+) | Ja, Demoprojekt als Vorlage |
| Sunshine Clouds 2 | [Wolken](../world/Wolken.md) | Godot 4.4+ (Add-on 2.7; Demo-Projekt auf 4.6) | Nein |
| Waterways | [Flüsse](../world/Fluesse.md) | Godot 4 (Add-on 0.2.1) | Version vor Einbau im Projekt prüfen |
| Spatial Gardener | [Streuen](../world/Streuen.md) | Godot 4.2+ (Add-on 1.4.1) | Ja |
| Godot Rapier Physics | [Physik](../world/Physik.md) | API-Features `api-4-4` … `api-4-7` | Nein (erst ab 4.4) |
| Cosmo Tree Gen | [Bäume](../world/Baeume.md) | Godot 4.6+ (Add-on 1.1.1, entwickelt mit 4.6.2) | Nein — Export aus 4.6-Projekt oder Godot heben |
| Godot AI | [Live-Editor](../godot/Live-Editor.md) | Godot 4.7+ (Add-on 4.6.1) | Nein |
| MifBlender | [MifBlender](../blender/MifBlender.md) | Blender 3.6–5.3 (kein Godot) | – |
| blender-skills | [Skill-Paket](../blender/Skill-Paket.md) | Blender, MCP-Client | – |
| glsl-studies | [GLSL-Studien](../shaders/GLSL-Studien.md) | GLSL ES 3.00 (WebGL2), keine Godot-Erweiterung | – |
| Terrain3D (Extra) | [Terrain3D](../extras/Terrain3D.md) | Release 1.1.0: Godot 4.5–4.8+; `main` 1.2.0-dev auf Godot 4.6 | Nein |
| Effekseer (Extra) | [Effekseer](../extras/Effekseer.md) | Godot-4-Plugin separat (`EffekseerForGodot4`); Plugin 1.80.2 verlangt Godot 4.6+, ältere 1.70e ab 4.4 | Nein ohne Prüfung/ältere Version |
| Jolt Physics (Extra) | [Jolt Physics](../extras/JoltPhysics.md) | C++17; in Godot 4.4 experimentell, ab 4.6 Standard für neue 3D-Projekte | Kein eingebautes Jolt in 4.3 |
| Material Maker (Extra) | [Material Maker](../extras/Material-Maker.md) | Eigenständige App auf Godot 4.7 (Version 1.8) | Kein Add-on |
| Recast Navigation (Extra) | [Recast Navigation](../extras/Recast-Navigation.md) | C++; in Godot ist Navigation eingebaut | – |
| ozz-animation (Extra) | [ozz-animation](../extras/ozz-animation.md) | C++17, keine Godot-Anbindung | – |
| WickedEngine (Extra) | [WickedEngine](../extras/WickedEngine.md) | C++-Engine, DX12/Vulkan/Metal | – |

## Regeln

- Godot-Version vor jedem Add-on-Einbau prüfen: `project.godot` (`config/features`), `plugin.cfg`, Release Notes des Repos.
- Nie ein 4.6+/4.7+-Add-on in Brandung (4.3) kopieren.
- Export-Weg für Brandung: Bäume in Godot 4.6 bauen und als GLB exportieren; Terrain/Partikel nur, wenn ein eigenes neueres Projekt geplant ist.
- Godot hebt man nur mit ausdrücklicher Freigabe des Nutzers.
