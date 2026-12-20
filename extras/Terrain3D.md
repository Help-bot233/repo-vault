---
typ: extra
titel: Terrain3D — Terrain-System für Godot 4
repo: TokisanGames/Terrain3D
repo_url: https://github.com/TokisanGames/Terrain3D
commit: "ea9067b"
stand: 2026-12-15
lizenz: MIT (Copyright 2023–2026 Cory Petkovsek, Roope Palmroos und Mitwirkende; LICENSE.txt)
godot: "4.5–4.8+ (Release 1.1.0); main: 4.6"
version: 1.2.0-dev (main); Release 1.1.0
extra: true
lokal: repos/Terrain3D
tags: [extras, terrain, godot, addon]
aliases: [Terrain3D, Terrain]
---

# Terrain3D — Terrain-System für Godot 4

Repo: https://github.com/TokisanGames/Terrain3D · MIT (Copyright 2023–2026 Cory Petkovsek, Roope Palmroos und Mitwirkende; `LICENSE.txt`)
Letztes Release: v1.1.0 (30.10.2026), laut Release Notes Godot 4.5–4.8+
Repo-Stand: `main` mit Add-on-Version `1.2.0-dev` (Commit `ea9067b`, 15.12.2026; Projektdatei auf Godot 4.6)
Lokal: `repos/Terrain3D` · Quellen-Notiz: [Terrain3D](../quellen/Terrain3D.md)

> [!warning] Extra — nur bei Bedarf
> **Nicht** in Brandung (Godot 4.3) einbauen. Release 1.1.0 verlangt Godot 4.5–4.8+. Auch nicht für kleine, von Hand gebaute Flächen oder einfache Hügel.

## Was das ist

Ein schnelles, editierbares Terrain-System für Godot 4, geschrieben als C++-GDExtension-Add-on. Es funktioniert mit offiziellen Godot-Builds und ist aus GDScript, C# und anderen Sprachen nutzbar. Das Terrain ist ein Clipmap-Mesh (LODs, die sich zur Kamera hin verdichten) und besteht aus Regionen.

## Wann benutzen

- Ein Godot-4.5+-Projekt braucht ein großes, bemaltes Terrain mit Höhen, Texturen, Löchern, Kollision und Vegetation.
- Du willst aus einer Höhenkarte (HTerrain, Gaea, World Creator, World Machine, Unity, Unreal oder ein beliebiges Heightmap-Format) ein Terrain bauen.
- Du brauchst Höhenabfragen zur Laufzeit (`get_height`, `get_normal`, `get_intersection`) statt teurer Physik-Raycasts.

## Features (aus der README)

- Terrain von 64 × 64 m bis 65,5 × 65,5 km (4295 km²), nicht zusammenhängende und unterschiedlich große Regionen.
- Bis zu 32 Texturen, bis zu 10 LOD-Stufen fürs Terrain-Mesh.
- Vegetations-Instancing mit bis zu 10 LODs und Schatten-Impostor.
- Skulptieren, Löcher, Texturen bemalen, Detiling, Farben und Nässe malen.
- Höhenkarten-Import aus HTerrain, Gaea, World Creator, World Machine, Unity, Unreal und jedem Heightmap-Exporteur.

## Aufbau (aus `doc/docs/introduction.md`)

- **Regionen:** Standard 256 × 256 m, einstellbar 64–2048 m; maximal 1024 Regionen (32 × 32). Region-Dateien heißen z. B. `terrain3d_01-02.res` und liegen im Datenordner.
- **Größenlimit:** maximal `32 × region_size` pro Seite, also höchstens 65.536 m.
- **Vertex-Painter:** Farben und Texturen werden pro Vertex interpoliert, nicht pixelgenau gemalt.
- **LOD:** Die Mesh-LODs liegen als Ringe um die Kamera und werden dort automatisch feiner.
- **Kollision (`doc/docs/collision.md`):** Modi `Dynamic/Game` (Standard, nur um die Kamera, node-los), `Dynamic/Editor`, `Full/Game`, `Full/Editor`, `Disabled`. Außerhalb von Regionen (Hintergrund) gibt es keine Kollision. Höhenabfragen ohne Physik: `Terrain3DData.get_height()`, `get_normal()`, `Terrain3D.get_intersection()` (Raymarching oder GPU-Tiefe).
- **Instancer (`doc/docs/instancer.md`):** MultiMesh-basiert für Bäume, Steine usw. bis zu 10 LODs; Partikel-Shader-Beispiel für Gras. Einschränkungen: ein Mesh pro Asset, keine Szenen-Transforms, keine individuelle Sichtbarkeitsprüfung (32-m-Zellen), keine Instanz-Kollision, kein VRAM-Schutz.
- **Upgrade:** Altes `addons/terrain_3d` entfernen und neues hineinkopieren, nicht darüberkopieren. Upgrade-Pfad-Tabelle in `doc/docs/installation.md` beachten.

## Aufbau des Repos

- `project/addons/terrain_3d/` — Add-on-Quelle im Demo-Projekt (`project/project.godot`).
- `project/demo/` — Demo-Szene; `doc/docs/` — Doku; `src/` — C++-Quelle; `tests/` — Tests.

## Einrichten (nur auf Wunsch des Nutzers)

1. Release-ZIP von GitHub oder den AssetLib-Eintrag 3134 für die passende Godot-Version laden.
2. `addons/` (und optional `demo/`) ins Projekt kopieren; `addons/terrain_3d` muss genau dort liegen.
3. Projekt → Projekteinstellungen → Plugins → `Terrain3D` aktivieren.
4. Terrain3D-Node anlegen, im Inspector `Data Directory` auf einen leeren Ordner setzen.
5. Demo `project/demo/Demo.tscn` mit F6 starten und prüfen.
6. Doku: https://terrain3d.readthedocs.io/en/stable/ (Version passend wählen).

## Grenzen

- Godot 4.5–4.8+ für Release 1.1.0; Brandung 4.3 wird nicht unterstützt. Welche Godot-Version ein anderes Release braucht, steht in dessen Release Notes.
- Keine Kollision im Hintergrund außerhalb der Regionen.
- Foliage-Instancer: keine Kollision, keine Szenen-Transforms, kein Schutz vor VRAM-Überlauf.
- Welt auf 1024 Regionen begrenzt.
- Welche Renderer und Plattformen gehen: `doc/docs/platforms.md` lesen; manches ist experimentell.

## Regeln

- Vor jedem Einbau die Godot-Version des Zielfeldes mit den Release Notes abgleichen. In Brandung nicht ohne Godot-Upgrade.
- Einbau nur auf ausdrücklichen Wunsch; danach die Demo-Szene prüfen.
- Quelle nennen: TokisanGames/Terrain3D, MIT, Dateipfad.
- Keine Parameter erfinden; aus Doku und Inspector lesen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/Terrain3D.md und die Doku unter repos/Terrain3D/doc/docs/ (besonders installation.md, introduction.md, collision.md).
Aufgabe: Prüfe, ob Terrain3D zu meinem Godot-Projekt passt (Version, Release 1.1.0 vs. main). Wenn ja: Beschreibe die Einrichtung für ein großes bemaltes Terrain mit Höhenkarte und Kollision. Wenn mein Projekt Godot 4.3 (Brandung) ist, sag klar, dass es nicht geht.
Grenzen: Nichts installieren oder in Brandung einbauen. Nur belegte Angaben und Parameter aus Vault und Repo.
Ergebnis: Klare Empfehlung, Schrittliste, Quelle (TokisanGames/Terrain3D, Dateipfad, MIT-Lizenz) und offene Punkte.
```
