---
typ: extra
titel: Jolt Physics — C++-Physikbibliothek
repo: jrouwe/JoltPhysics
repo_url: https://github.com/jrouwe/JoltPhysics
commit: "e1e237b"
stand: 2026-12-16
lizenz: MIT (Copyright 2021 Jorrit Rouwe)
godot: "– (in Godot eingebaut ab 4.4)"
version: 5.7.0
extra: true
lokal: repos/JoltPhysics
tags: [extras, physik, cpp]
aliases: [Jolt, Jolt Physics, JoltPhysics]
---

# Jolt Physics — C++-Physikbibliothek

Repo: https://github.com/jrouwe/JoltPhysics · MIT (Copyright 2021 Jorrit Rouwe)
Version: 5.7.0 (`JPH_VERSION_MAJOR 5`, `MINOR 7`, `PATCH 0` in `Jolt/Core/Core.h`); auf `master` stehen danach unveröffentlichte Änderungen.
Stand: Commit `e1e237b`, 16.12.2026 · Lokal: `repos/JoltPhysics` · Quellen-Notiz: [JoltPhysics](../quellen/JoltPhysics.md)

> [!warning] Extra — nur bei Bedarf
> Dieses Repo ist die C++-Bibliothek, kein Godot-Add-on. Für Godot-Projekte zuerst [Physik](../world/Physik.md) (Rapier) oder die eingebaute Physik prüfen.

## Was das ist

Eine Multithread-fähige Starrkörper-Physik- und Kollisionsbibliothek in C++17, gedacht für Spiele und VR. Sie wird u. a. in „Horizon Forbidden West“ und „Death Stranding 2“ verwendet. Jolt ist außerdem die Physik-Engine, die in Godot als Alternative eingebaut ist.

## Wann benutzen

- Du brauchst Physik in einer C++-Anwendung oder Engine.
- Du willst verstehen, wie Godots eingebaute Jolt-Physik funktioniert oder wo ihre Grenzen liegen.
- Du suchst eine Referenz für bestimmte Physik-Themen (Determinismus, Fahrzeuge, Ragdolls, Soft Bodies, Charaktere).

**Nicht benutzen**, wenn in Godot schon Godot-Physik oder Rapier ([Physik](../world/Physik.md)) ausreicht.

## Godot-Bezug

- Godot 4.4: Jolt wurde als experimentelle Alternative eingebaut (Projekt-Einstellungen → Physik → 3D → Physics Engine).
- Godot 4.6: Jolt ist Standard für neue 3D-Projekte; bestehende Projekte behalten ihre Einstellung.
- Brandung läuft auf Godot 4.3. Dort gibt es kein eingebautes Jolt. Die frühere Erweiterung `godot-jolt/godot-jolt` ist ein eigenes Repo und wird nur noch gepflegt.
- Wenn in einem Godot-Projekt die Physik-Engine gewechselt werden soll: Das ist eine Projektänderung. Vorher mit dem Nutzer abstimmen und danach testen.

## Features (aus der README)

- Starrkörper mit kontinuierlicher Kollision (CCD). Formen: Kugel, Box, Kapsel, Tapered Capsule, Zylinder, Tapered Cylinder, Convex Hull, Ebene, Compound, Mesh, Terrain (Heightfield).
- Constraints: Fixed, Point, Distance (mit Federn), Hinge, Slider, Cone, Rack and Pinion, Gear, Pulley, Spline-Pfade, Swing-Twist, 6 DOF; Motoren.
- Abfragen: Raycasts, Shape-vs-Shape, Shape-Casts, Broadphase-Abfragen, Sensoren.
- Ragdolls (hartes/weiches Keying, Motorsteuerung), Charaktere (Rigid-Body oder virtuell), Fahrzeuge (Räder, Ketten, Motorräder).
- Soft Bodies (Kanten-, Biege-, Cosserat-Rod-, Volumen-, Tether-Constraints, Druck) und Kollision mit Starrkörpern.
- GPU-Haarsimulation (Strand-basiert, Cosserat-Rods), Auftrieb im Wasser.
- Optionaler Double-Precision-Modus für große Welten.
- Deterministische Simulation (Grenzen im Abschnitt „Deterministic Simulation“ der Doku beachten).

## Technik

- C++17, nur Standardbibliothek, kein RTTI, keine Exceptions.
- Compiler: Visual Studio 2022+, Clang 16+, GCC 12+.
- CPU: x86/x64 mindestens SSE2 (optional SSE4.1/AVX/AVX2/AVX512), ARM64 mit NEON.
- Ordner: `Jolt/` (Quellcode), `HelloWorld/` (Einstieg), `Samples/` (Beispiele zu jedem Feature), `UnitTests/`, `Docs/` (u. a. `ReleaseNotes.md`, `APIChanges.md`), `PerformanceTest/`, `Build/` (CMake).

## Grenzen

- Kein Godot-Add-on und keine GDScript-Schnittstelle; das ist die C++-Bibliothek.
- Godot bringt sein eigenes Jolt-Modul mit; es kann von der aktuellen Jolt-Version abweichen.
- Deterministische Simulation hat laut Doku Grenzen; nicht als garantiert auf allen Plattformen annehmen.
- Die API ändert sich zwischen Versionen; vor einem Update `Docs/APIChanges.md` lesen.

## Regeln

- Für normale Godot-Arbeit zuerst die Bordmittel prüfen; Rapier steht in [Physik](../world/Physik.md).
- Keine Engine- oder Add-on-Installation ohne ausdrücklichen Wunsch.
- Quelle nennen: jrouwe/JoltPhysics, MIT, Dateipfad.
- Version vor einer Aussage im Code prüfen (`Jolt/Core/Core.h`), nicht schätzen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/JoltPhysics.md und die passenden Header/Doku in repos/JoltPhysics.
Aufgabe: Erkläre mir, wie Jolt <Thema, z. B. deterministische Simulation oder Fahrzeug-Constraints> umsetzt, und ob Godots eingebaute Jolt-Physik in meiner Godot-Version das schon abdeckt.
Grenzen: Extra nur als Referenz lesen, nichts bauen oder installieren, keine Godot-Add-on-Funktion behaupten. Nur belegte Angaben aus Vault und Repo; Version im Code prüfen.
Ergebnis: Kurze Erklärung, Empfehlung (Bordmittel oder nicht), Quelle (jrouwe/JoltPhysics, Dateipfad, MIT-Lizenz).
```
