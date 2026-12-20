---
typ: extra
titel: WickedEngine — C++-3D-Engine
repo: turanszkij/WickedEngine
repo_url: https://github.com/turanszkij/WickedEngine
commit: "24ce1c5"
stand: 2026-12-16
lizenz: MIT (Copyright 2026 Turánszki János)
godot: "–"
extra: true
lokal: repos/WickedEngine
tags: [extras, engine, cpp, rendering]
aliases: [WickedEngine, Wicked Editor]
---

# WickedEngine — C++-3D-Engine

Repo: https://github.com/turanszkij/WickedEngine · MIT (Copyright 2026 Turánszki János, `LICENSE.txt`)
Stand: Commit `24ce1c5`, 16.12.2026 · Lokal: `repos/WickedEngine` · Quellen-Notiz: [WickedEngine](../quellen/WickedEngine.md)

> [!warning] Extra — nur bei Bedarf
> Kein Godot-Add-on. Nur lesen, wenn du eine C++-Engine oder eine konkrete Rendering-Vorlage brauchst. **Nicht** für normale Godot-Arbeit oder Brandung.

## Was das ist

Eine Open-Source-3D-Engine in C++ mit modernem Renderer, eigenständigem 3D-Editor, Lua-Skripting und Beispielprojekten. Nutzbar als C++-Framework, als Editor oder zum Lernen.

Renderer: DirectX 12 auf Windows (Standard), Vulkan auf Linux und optional auf Windows, Metal auf Apple. Plattformen: Windows, Linux, macOS, iOS, Xbox Series X|S, PlayStation 5 (Konsolen-Build-Dateien sind privat).

## Wann benutzen

- Du brauchst eine Vorlage für ein Rendering-Verfahren (Schatten, globale Beleuchtung, Raytracing, Partikel, Terrain, Ozean) und willst sehen, wie es in einer echten Engine umgesetzt ist.
- Du entwickelst eine C++-Anwendung und willst WickedEngine als Bibliothek nutzen.
- Du willst die Architektur einer ECS-basierten Engine verstehen.

**Nicht benutzen** für normale Godot-Arbeit oder Brandung: Es gibt keine Godot-Anbindung, und das Repo ist mit rund 1 GB flach geklont, weil viele Assets enthalten sind.

## Aufbau

- `WickedEngine/` — Quellcode der Bibliothek.
- `Editor/` — Wicked Editor.
- `Samples/` — Beispielprojekte (u. a. `Template_Windows`, `Template_MacOS`, `Template_iOS`, `Tests`).
- `Content/` — Modelle, Skripte und Doku (Editor-Manual als PDF, C++- und Lua-Dokumentation).
- `features.txt` — vollständige Feature-Liste.
- `WickedEngine.sln` — Visual Studio; alternativ CMake.

## Wichtige Features (aus `features.txt`)

- PBR, Normal/Displacement/Parallax Occlusion Mapping, Echtzeit-Planarreflexionen, Cube-Reflexionen, Brechung.
- Beleuchtung: gerichtetes Licht mit kaskadierten Schattenkarten, Spot- und Punktlichter, Schattenwürfe, SSAO/HBAO/MSAO, Screen Space Contact Shadows.
- Globale Beleuchtung: Voxel GI, Surfel GI, DDGI, SSGI, Lightmap-Backen per GPU-Path-Tracing.
- Raytracing und Pathtracing auf der GPU (DXR und Vulkan Raytracing).
- Ozean-Simulation per FFT, SPH-Fluidsimulation, GPU-Partikel, Haar-/Gras-Partikelsysteme, Impostor-System.
- Prozeduraler Terrain-Generator, virtuelle Texturen, Texture Streaming, Tiled Forward Rendering, Occlusion Culling.
- Animation: Skelettanimation, Morph Targets, Humanoid-Rig, Animation-Retargeting, Inverse Kinematik.
- Physik: Starrkörper, Soft Body, Ragdoll, Fahrzeuge, Charaktere.
- Lua-Skripting, Entity-Component-System, Job-System, 3D-Pathfinding.
- Import: OBJ, FBX, glTF/GLB, VRM/VRMA, PLY; natives Format `WISCENE`.

## Bauen (nur auf Wunsch)

- Windows: `WickedEngine.sln` in Visual Studio öffnen und starten; oder `cmake -B build` und `cmake --build build --config Release`.
- Linux: CMake (3.7+), C++17-Compiler, SDL2 (`libsdl2-dev`).
- macOS/iOS: die mitgelieferten Xcode-Projekte.
- Wichtig: Programme aus dem richtigen Arbeitsordner starten (Projektordner, nicht Build-Ordner), sonst werden Assets nicht gefunden. Bei Abstürzen `log.txt` im Arbeitsordner prüfen und mit dem Argument `debugdevice` starten.

## Grenzen

- C++-Engine, kein Godot-Plugin und keine fertige Brücke nach Godot.
- Viele Effekte setzen DX12/Vulkan mit Raytracing-Unterstützung voraus; sie lassen sich nicht 1:1 in Godot-Shader übertragen.
- Konsolen-Builds sind ohne private Erweiterungsdateien nicht möglich.
- Nicht als Ersatz für die Godot-Pipeline von Brandung gedacht.

## Regeln

- Nur für C++-Arbeit oder als konkrete Rendering-Vorlage lesen; nicht in Godot-Projekte einbauen wollen.
- Bei Übernahme von Code: MIT-Hinweis und Dateipfad nennen.
- Nichts bauen oder installieren, nur weil es hier steht.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/WickedEngine.md und die passenden Quellen in repos/WickedEngine.
Aufgabe: Erkläre mir, wie WickedEngine <Verfahren, z. B. kaskadierte Schatten oder Voxel-GI> umsetzt, und ob sich die Idee als Vorlage für mein Projekt eignet. Nenne die konkreten Dateien im Repo.
Grenzen: Extra nur als Vorlage lesen, nichts bauen oder installieren. Keine Godot-Anbindung behaupten. Nur belegte Angaben aus Vault und Repo.
Ergebnis: Kurze Erklärung, Übertragbarkeit, Quelle (turanszkij/WickedEngine, Dateipfade, MIT-Lizenz).
```
