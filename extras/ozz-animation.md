---
typ: extra
titel: ozz-animation — C++-Skelettanimation
repo: guillaumeblanc/ozz-animation
repo_url: https://github.com/guillaumeblanc/ozz-animation
commit: "744eb9d"
stand: 2026-08-01
lizenz: MIT (Copyright 2020 Guillaume Blanc; LICENSE.md)
godot: "–"
version: 0.17.0
extra: true
lokal: repos/ozz-animation
tags: [extras, animation, cpp]
aliases: [ozz, ozz-animation]
---

# ozz-animation — C++-Skelettanimation

Repo: https://github.com/guillaumeblanc/ozz-animation · MIT (Copyright 2020 Guillaume Blanc; `LICENSE.md`)
Version: 0.17.0 (`CHANGES.md`)
Stand: Commit `744eb9d`, 01.08.2026 · Lokal: `repos/ozz-animation` · Quellen-Notiz: [ozz-animation](../quellen/ozz-animation.md)

> [!warning] Extra — nur bei Bedarf
> Kein Godot-Plugin. Für Godot-Projekte zuerst Godots AnimationTree und Skeleton3D prüfen. Dieses Repo ist für C++-Animation oder als Referenz.

## Was das ist

Eine Open-Source-C++-Bibliothek und ein Werkzeugset für 3D-Skelettanimation. Die Laufzeit lädt, sampelt und mischt Animationen; sie ist renderer- und engine-unabhängig, datenorientiert und auf wenig Speicher und hohe Geschwindigkeit ausgelegt. Das Toolset konvertiert gängige Formate (glTF, FBX, Collada, Obj, 3ds, dxf) in optimierte ozz-Laufzeitdaten; Offline-Bibliotheken erlauben eigene Konverter.

## Wann benutzen

- Du brauchst Animations-Playback, Blending, IK oder Root Motion in einer C++-Anwendung.
- Du willst eine Vorlage für kompakte Animationsdaten, Blending-Jobs oder Zwei-Knochen-IK.
- Du baust eine eigene Engine und suchst eine kleine, abhängigkeitsfreie Animationslaufzeit.

**Nicht benutzen** für Godot-Projekte: Godot bringt Skeleton3D, AnimationPlayer und AnimationTree mit.

## Laufzeit (aus `include/ozz/animation/runtime/`)

- `animation.h`, `skeleton.h`, `track.h` — Grunddaten.
- `sampling_job.h`, `track_sampling_job.h` — Sampling.
- `blending_job.h`, `motion_blending_job.h` — Animations- und Root-Motion-Blending.
- `local_to_model_job.h` — Skelettraum-Umrechnung.
- `ik_aim_job.h`, `ik_two_bone_job.h` — IK.
- `track_triggering_job.h` — Ereignisse in Tracks.
- `skeleton_utils.h`, `animation_utils.h` — Hilfsfunktionen.

## Werkzeuge und Aufbau

- `src/` — Quellcode (Laufzeit, Offline, Tools), u. a. `src/animation/offline/tools/reference.json` für die `*2ozz`-Konfiguration.
- `include/ozz/` — öffentliche Header (u. a. `animation/runtime/`, `animation/offline/`, `base/`).
- `samples/` — Beispiele (Playback, Blending, Motion Extraction/Playback u. a.).
- `howtos/` — Anleitungen.
- `test/`, `extern/` — Tests und Abhängigkeiten für Samples und Tools.
- Build: CMake (`CMakeLists.txt`); offizielle Doku unter http://guillaumeblanc.github.io/ozz-animation/.

## Plattformen

Getestet auf WebAssembly, Linux, macOS und Windows, für x86, x86-64 und ARM. Die Laufzeit (`ozz_base`, `ozz_animation`, `ozz_geometry`) braucht nur C++17 und die C/C++-Standardbibliotheken; kein OS-Code. Samples, Tools und Tests brauchen zusätzliche Bibliotheken (glfw, tinygltf, FBX SDK, jsoncpp, gtest …), die nicht mit der Laufzeit ausgeliefert werden müssen.

## Grenzen

- Kein Renderer, keine Engine, kein Godot-Plugin; nur Animation.
- Die `*2ozz`-Konfiguration hat sich in 0.16.0 geändert (`animations.tracks` ist jetzt ein Objekt); `CHANGES.md` lesen.
- Externe Abhängigkeiten nur für Tools und Samples, nicht für die Laufzeit.
- Keine Aussage über Performance ohne Messung.

## Regeln

- In Godot zuerst Bordmittel verwenden.
- Version und API vor einer Aussage im Code prüfen (`CHANGES.md`, Header).
- Quelle nennen: guillaumeblanc/ozz-animation, MIT, Dateipfad.
- Nichts bauen oder installieren ohne Wunsch des Nutzers.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/ozz-animation.md und die passenden Header und Howtos in repos/ozz-animation.
Aufgabe: Erkläre mir, wie ich mit ozz-animation in einer C++-Anwendung Animationen lade, sample und zwei Clips mische (oder Root Motion extrahiere). Nenne die echten Header, Jobs und Build-Schritte.
Grenzen: Extra nur als Referenz lesen, nichts bauen oder installieren. Keinen Godot-Ersatz daraus machen. Nur belegte Angaben aus Vault und Repo.
Ergebnis: Kurze Schrittliste mit Code-Stellen, Quelle (guillaumeblanc/ozz-animation, Dateipfad, MIT-Lizenz).
```
