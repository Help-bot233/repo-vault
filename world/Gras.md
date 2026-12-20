---
typ: thema
titel: Gras — GodotGrass
repo: 2Retr0/GodotGrass
repo_url: https://github.com/2Retr0/GodotGrass
commit: "3785bec"
stand: 2024-08-15
lizenz: MIT
godot: "4.3"
extra: false
lokal: repos/GodotGrass
tags: [welt, gras, godot, shader]
aliases: [Gras, Grasfeld, GodotGrass]
---

# Gras — GodotGrass

Repo: https://github.com/2Retr0/GodotGrass · MIT (Ethan Truong, 2024)
Stand: Commit `3785bec`, 15.08.2024 · Lokal: `repos/GodotGrass` · Quellen-Notiz: [GodotGrass](../quellen/GodotGrass.md)

> [!info] Auf einen Blick
> - **Was:** Dichtes, windbewegtes Grasfeld als `MultiMeshInstance3D` mit eigenem Shader, inspiriert von „Ghost of Tsushima“.
> - **Godot:** 4.3 Demoprojekt (Forward+), kein Add-on, keine `plugin.cfg`.
> - **Für Brandung:** Ja, als Vorlage geeignet (Godot 4.3).

## Wann benutzen

- Dichtes, windbewegtes Grasfeld in Godot 4.3/4.x.
- Du brauchst einen erprobten Gras-Shader mit Klingenbiegung, Clumping, Wind und Tile-LOD.
- **Nicht** als fertiges Plugin behandeln: keine `plugin.cfg`, keine Editor-Installation.

## Dateien

- `assets/shaders/spatial/grass.gdshader` — Gras-Shader.
- `assets/grass/mat_grass.tres` — Material mit `clump_noise` und `wind_noise`.
- `assets/grass/grass_high.obj`, `assets/grass/grass_low.obj` — Klingen-Meshes.
- `assets/heightmap.tres` — NoiseTexture2D als Höhenkarte.
- `main.gd` — Tiles, LOD, Höhenkarte, Spielerposition.
- `assets/shaders/spatial/ground.gdshader` — passender Boden.

## Aufbau (aus `main.gd`)

- Tile-Größe 5 m, Karte ±200 m (`TILE_SIZE=5.0`, `MAP_RADIUS=200.0`), also 80×80 = 6400 Tiles.
- 5 LOD-Stufen nach Abstand zur Mitte: <12 m Dichte 1.0, <40 m 0.5, <70 m 0.25, <100 m 0.1, sonst 0.02. Die ersten zwei nutzen `grass_high.obj`, die letzten drei `grass_low.obj`.
- Instanzen pro Tile: `row_size = ceil(5 * lerp(0,10,density))`; bei Dichte 1.0 sind das 50×50 = 2500 Halme pro 5-m-Tile.
- Tiles werden jeden Physics-Frame um den Spieler versetzt (`tile_id`), nicht neu erzeugt.
- Höhenkarte: 512×512-Noise, `HeightMapShape3D` für Kollision, `heightmap_scale=5.0`; der Shader verschiebt die Halme auf die Höhe.
- Schatten sind standardmäßig an und laut README sehr teuer. Für Tests zuerst ausschalten.

## Shader-Parameter

- `clumping_factor` 0…1 (Standard 0.5), `wind_speed` 0…5 (Standard 1.0).
- `base_color`, `tip_color`, `subsurface_scattering_color`.
- Globale Uniforms, die das Spiel setzen muss: `heightmap`, `heightmap_scale`, `player_position`.
- Der Shader biegt Halme nach Höhe, dickt sie im Bildraum auf, färbt nach Höhe (AO) und mischt die Normale mit `(0,1,0)` für die Ferne.
- Spielernähe macht `crushed_factor` das Gras platt (Radius etwa 0,9 m).
- `render_mode cull_disabled, ensure_correct_normals`; nutzt `ANISOTROPY`.

## Übernahme in ein anderes Projekt

1. Shader, `mat_grass.tres`, beide OBJ-Meshes und die Höhenkarte kopieren.
2. Globale Uniforms setzen: `RenderingServer.global_shader_parameter_set("heightmap", tex)`, `...("heightmap_scale", 5.0)`, jeden Physics-Frame `...("player_position", spieler.global_position)`.
3. Pro 5-m-Tile ein `MultiMeshInstance3D` mit `material_override`, `extra_cull_margin=1.0`; Mesh je nach Abstand tauschen.
4. Höhenkarte und Terrain müssen dieselbe Skala und Ausrichtung haben, sonst schwebt oder versinkt das Gras.
5. Forward+ verwenden; auf anderen Renderern zuerst globale Uniforms und `ANISOTROPY` testen.

## Grenzen

- Platzierung läuft auf der CPU; kein Compute-Shader.
- Tile-LOD-Wechsel ist sichtbar (README nennt das ausdrücklich).
- Das Demo erzeugt 6400 Tiles; für ein echtes Spiel Anzahl und Radius anpassen.
- Kein fertiges Plugin, keine Editor-Werkzeuge, keine Garantie für andere Godot-Versionen als 4.3.

## Im Brandung-Projekt

- Brandung läuft auf Godot 4.3 und hat bereits `scripts/world/grass_field.gd`.
- Erst diese Datei lesen und die vorhandene Grasfläche verstehen. Nichts ersetzen, ohne dass der Nutzer es verlangt.
- Quelle bei Übernahme nennen: 2Retr0/GodotGrass, MIT, Dateipfad.

## Regeln

- Nur belegte Werte aus dieser Datei oder dem Repo verwenden; keine Parameter erfinden.
- Nichts installieren; das Demo ist eine Vorlage, kein Add-on.
- Bei Übernahme Quelle nennen: 2Retr0/GodotGrass, Dateipfad, MIT-Lizenz.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Gras.md und die dort genannten Dateien in repos/GodotGrass.
Aufgabe: Setze in meinem Godot-4.3-Projekt ein dichtes, windbewegtes Grasfeld nach dem Vorbild von GodotGrass um (Shader, Material, Klingen-Meshes, Tile-LOD). Passe Anzahl und Radius an mein Terrain an.
Grenzen: Nur belegte Parameter und Dateipfade aus Vault und Repo verwenden. Nichts installieren. Vorhandene Dateien zuerst lesen und nur auf meinen Wunsch ändern.
Ergebnis: Kurz nennen, was du geändert hast, welche Quelle du übernommen hast (Repo, Dateipfad, MIT-Lizenz) und wie du es geprüft hast.
```
