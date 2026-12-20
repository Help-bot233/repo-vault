---
typ: extra
titel: Recast Navigation — Navmesh und Wegfindung
repo: recastnavigation/recastnavigation
repo_url: https://github.com/recastnavigation/recastnavigation
commit: "9f4ce64"
stand: 2026-02-27
lizenz: Zlib (License.txt)
godot: "– (Godots Navigation nutzt Recast)"
extra: true
lokal: repos/recastnavigation
tags: [extras, navmesh, ki, cpp]
aliases: [Recast, Detour, Recast Navigation]
---

# Recast Navigation — Navmesh und Wegfindung

Repo: https://github.com/recastnavigation/recastnavigation · Zlib-Lizenz (Copyright 2009 Mikko Mononen; `License.txt`)
Version: letzter Eintrag in `CHANGELOG.md` ist 1.6.0 (21.05.2023), danach unveröffentlichte Änderungen auf `main`
Stand: Commit `9f4ce64`, 27.02.2026 · Lokal: `repos/recastnavigation` · Quellen-Notiz: [recastnavigation](../quellen/recastnavigation.md)

> [!warning] Extra — nur bei Bedarf
> In Godot zuerst die eingebaute Navigation verwenden (`NavigationRegion3D`, `NavigationAgent3D`, `NavigationServer3D`). Dieses Repo ist keine Godot-Erweiterung.

## Was das ist

Das Navmesh-Werkzeug, das laut README in Unity, Unreal, Godot, O3DE und vielen Spielen die KI-Navigation antreibt. Es besteht aus:

- `Recast/` — Navmesh-Erzeugung aus Dreiecks-Meshes.
- `Detour/` — Laufzeit: Navmesh laden, Wegfindung, Abfragen.
- `DetourTileCache/` — gekacheltes Navmesh mit Streaming für große Level und offene Welten.
- `DetourCrowd/` — Agentenbewegung, Kollisionsvermeidung, Crowd-Simulation.
- `DebugUtils/` — Debug-Darstellung.
- `RecastDemo/` — vollständige Demo-App.
- `Tests/` — Unit-Tests.

## Wann benutzen

- Du brauchst Navmesh-Erzeugung oder Wegfindung in einer C++-Anwendung oder Engine.
- Du willst verstehen, wie Navmeshes aus Level-Geometrie entstehen (Voxel, Filter, Regionen, Polygone).
- Du prüfst, mit welchen Parametern Godots Navigation arbeitet, oder brauchst die Recast-Demo zum Ausprobieren.

**Nicht benutzen** für normale Godot-Aufgaben: Godot hat Navigation eingebaut, und Recast steckt laut README bereits dahinter.

## So funktioniert es (aus der README)

1. Recast rastert die Eingabe-Dreiecke in Voxel.
2. Nicht begehbare Voxel werden gefiltert und entfernt.
3. Die begehbaren Flächen werden in polygonale Regionen geteilt.
4. Die Regionen werden zu einem Navmesh neu trianguliert.

Einzelnes Navmesh: einfach, statisch. Gekacheltes Navmesh: unterstützt Re-Baking, hierarchische Wegplanung und Streaming.

## Technik

- C++98-kompatibler Compiler reicht; keine Abhängigkeiten.
- Build über CMake oder die Projektdateien; Anleitung in `Docs/_2_BuildingAndIntegrating.md`.
- Einstieg zum Lernen: `RecastDemo/Source/Sample_SoloMesh.cpp` (Navmesh bauen), `Tool_NavMeshTester.cpp` (Pfade mit Detour).
- Doku: https://recastnav.com (aus den Quellen und `Docs/` erzeugt).

## Grenzen

- Nur C++-Module, keine GDScript-/Godot-Schnittstelle.
- Keine fertige Komponente für ein Spiel; Geometrie, Agenten und Integration muss man selbst anbinden.
- Re-Baking, Streaming und hierarchische Wegplanung brauchen ein gekacheltes Navmesh.
- Keine Aussage über Performance ohne Messung im eigenen Level.

## Regeln

- In Godot-Projekten zuerst Bordmittel vorschlagen; Recast nur, wenn es einen konkreten Grund gibt.
- Zlib-Lizenz beachten: bei Übernahme Quelle und Lizenzhinweis mitliefern; Änderungen als geändert kennzeichnen.
- Nichts bauen oder installieren, nur weil es hier steht.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/Recast-Navigation.md und die passenden Dateien in repos/recastnavigation.
Aufgabe: Erkläre mir, wie Recast aus Level-Geometrie ein Navmesh baut (Voxel, Filter, Regionen, Triangulierung) und welche Schritte ich in C++ brauche, um Detour für Wegfindung einzubinden. Wenn ich das in Godot lösen will, sag zuerst, ob die eingebaute Navigation reicht.
Grenzen: Extra nur als Referenz lesen, nichts bauen oder installieren. Nur belegte Angaben aus Vault und Repo.
Ergebnis: Kurze Erklärung, Schrittliste, Quelle (recastnavigation/recastnavigation, Dateipfad, Zlib-Lizenz).
```
