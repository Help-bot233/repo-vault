---
typ: thema
titel: Bäume — Cosmo Tree Gen
repo: FrogCosmonaut/cosmo_tree_gen
repo_url: https://github.com/FrogCosmonaut/cosmo_tree_gen
commit: "33d6dc8"
stand: 2026-11-22
lizenz: MIT
godot: "4.6+"
version: 1.1.1
extra: false
lokal: repos/cosmo_tree_gen
tags: [welt, baeume, godot, addon]
aliases: [Bäume, Baumgenerator, Cosmo Tree Gen]
---

# Bäume — Cosmo Tree Gen

Repo: https://github.com/FrogCosmonaut/cosmo_tree_gen · MIT (`LICENSE.md`)
Add-on-Version 1.1.1, Godot 4.6+ (entwickelt mit 4.6.2)
Stand: Commit `33d6dc8`, 22.11.2026 · Lokal: `repos/cosmo_tree_gen` · Quellen-Notiz: [cosmo_tree_gen](../quellen/cosmo_tree_gen.md)

> [!info] Auf einen Blick
> - **Was:** Prozeduraler Baumgenerator für Godot 4: Bäume live im Editor bauen, als Preset speichern, als GLB/glTF mit LODs, Kollision und Impostor exportieren.
> - **Godot:** 4.6 oder neuer — **nicht** in Brandung (4.3) nutzbar.
> - **Add-on-Ordner:** `addons/cosmo_tree_gen/`

## Harte Voraussetzung

- Godot 4.6 oder neuer. Brandung läuft auf Godot 4.3 — das Add-on lässt sich dort **nicht** aktivieren.
- Wege: (a) eigenes 4.6-Projekt, Bäume bauen und als GLB exportieren, dann in Brandung importieren; (b) Brandung zuerst auf 4.6 heben. Ohne diesen Schritt nicht einbauen.

## Installation

- `addons/cosmo_tree_gen/` nach `res://addons/cosmo_tree_gen/` kopieren (Pfad muss genau stimmen).
- Projekt → Projekt-Einstellungen → Plugins aktivieren. Danach erscheinen Einstellungen unter `Projekt-Einstellungen > Cosmo Tree Gen`.

## Arbeitsablauf

1. `CosmoTreeGen`-Node hinzufügen.
2. Toolbar > Preset > Ash (oder Bush/Low Poly Bush/Low Poly Tree; 7 weitere Presets im `demo`-Ordner).
3. `trunk_params`, `branch_levels`, `foliage_params` im Inspector ändern.
4. `Seed` drücken, bis die Form passt. Gleicher Seed + gleiche Parameter = gleicher Baum.
5. Materialien setzen: `bark.tres` für Stamm, `leaves_01.tres`/`leaves_03.tres` für Blattkarten, `foliage.tres` für Icospheres (hat UV1 Triplanar).
6. Optional `generate_lod` und Kollision einschalten.
7. `Export glb/glTF`, Optionen prüfen, speichern.

## Aufbau

- **Stamm:** `CosmoTrunkParams` (height 4.5 m, radius_bottom 0.35 m, radius_top 0.1 m, lean 0.6, wobble 0.15, flare 0, roots).
- **Äste:** Liste aus `CosmoBranchLevel`; Standard count 6, start 0.4, end 0.9, angle 50°, length 0.4 (Anteil des Elternasts), radius 0.6, segments 3, gnarl 0.3, up_force 0.5, broken_chance 0.
- **Laub:** `CosmoFoliageParams`, Typ Icospheres oder Leaves. Icosphere-Radius 1.0 m, subdivisions 1 = 80 Dreiecke (0=20, 1=80, 2=320, 3=1280, 4=5120). Blattkarten: 12 pro Ast, 0.6 m hoch, doppelt gekreuzt, Canopy-Normals 0.8, inneres AO 0.35.
- Alles baut aufeinander auf: Äste relativ zum Elternast, Laub am letzten Astlevel.

## LOD, Kollision, Export

- **LODs:** `generate_lod`; Standard LOD1 0.4, LOD2 0.15 der Dreiecke, bei 50 m und 100 m; `lod_trunk_share` 0.33.
- **Impostor:** Standard Static, 512 px; Octahedral 12×12 = 144 Ansichten, 1024 px Atlas; Abstand 150 m. Static reicht für Kameras nahe am Boden, Octahedral für Draufsicht/Orbit.
- **Kollision:** `Simple Convex`, `Multiple Convex`, `Trimesh`; Laub `Hull` oder `Spheres`. Nur mit „Include Collisions“ exportieren.
- „Use External Material“ eingeschaltet lassen, sonst gehen Shader (Blattwind) verloren. Das gilt nur im selben Projekt; ein GLB in ein anderes Projekt nimmt die Materialien nicht mit.
- Der Import setzt `custom_aabb`, Sichtbarkeitsbereiche und schaltet Godots automatische LODs ab. Nicht wieder einschalten.
- Geänderte LOD-/Impostor-Einstellungen brauchen einen neuen Export.

## Batch

- `demo/batch_generator.gd` kopieren oder eigenes `@tool`-Skript:
  `CosmoTreeGen.new()` → `auto_generate=false` → `apply_preset()` → Parameter variieren → `generate()` → `await export_gltf(pfad, {"Use External Material": true})` → `free()`.
- `export_gltf()` funktioniert nur im Editor. Optionen: „Include Collisions“, „Export Images“, „Use External Material“, „Impostor“ (0 None, 1 Static, 2 Octahedral).
- Seed über `set_random_seed()` und `absi()` für Dateinamen.

## Grenzen

- Godot 4.6+; nicht in Brandung 4.3.
- Kein Alter-Slider (Roadmap), keine Früchte/Stümpfe (Roadmap).
- Der Impostor hat keinen Wind; Static sieht von oben wie eine Karte aus.
- Presets speichern keine LOD-/Kollisionseinstellungen.
- Quelle bei Übernahme nennen: FrogCosmonaut/cosmo_tree_gen, MIT.

## Regeln

- Nie in ein Godot-4.3-Projekt kopieren. Export-Weg (GLB) oder Godot-Upgrade mit Freigabe.
- Nichts installieren oder aktivieren ohne Auftrag.
- Maße und Parameter aus dieser Datei oder dem Repo; nichts schätzen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Baeume.md und die dort genannten Dateien in repos/cosmo_tree_gen.
Aufgabe: Baue in einem eigenen Godot-4.6-Projekt drei Bäume (z. B. Ash und zwei Varianten) mit Cosmo Tree Gen, aktiviere LOD und Kollision und exportiere sie als GLB für mein Godot-4.3-Projekt.
Grenzen: Das Add-on nicht in das 4.3-Projekt kopieren. Nur belegte Parameter aus Vault und Repo verwenden, nichts installieren, Dateien zuerst lesen.
Ergebnis: Kurz nennen, was du gebaut und geändert hast, die Quelle (FrogCosmonaut/cosmo_tree_gen, Dateipfad, MIT-Lizenz) und wie du Export und Import geprüft hast.
```
