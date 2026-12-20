---
typ: thema
titel: Physik — Godot Rapier Physics
repo: appsinacup/godot-rapier-physics
repo_url: https://github.com/appsinacup/godot-rapier-physics
commit: "d65ee51"
stand: 2026-12-12
lizenz: MIT
godot: "4.4–4.7 (API-Features)"
extra: false
lokal: repos/godot-rapier-physics
tags: [welt, physik, godot, addon]
aliases: [Physik, Rapier, Godot Rapier Physics]
---

# Physik — Godot Rapier Physics

Repo: https://github.com/appsinacup/godot-rapier-physics · MIT
Doku: https://godot.rapier.rs/ · Fortschritt: https://godot.rapier.rs/docs/progress/
Stand: Commit `d65ee51`, 12.12.2026 · Lokal: `repos/godot-rapier-physics` · Quellen-Notiz: [godot-rapier-physics](../quellen/godot-rapier-physics.md)

> [!info] Auf einen Blick
> - **Was:** 2D- und 3D-Physik-Server für Godot als Ersatz für die eingebaute Physik (Rust-Bibliothek Rapier, Flüssigkeiten über Salva).
> - **Godot:** API-Features `api-4-4` … `api-4-7` — **nicht** für Brandung 4.3.
> - **Achtung:** Austausch der Physik-Engine ist eine Projektänderung. Nur auf Wunsch, danach testen.

## Was das ist

Ein 2D- und 3D-Physik-Server für Godot, der die eingebaute Physik ersetzt (Drop-in). Kern ist die Rust-Bibliothek Rapier; für Flüssigkeiten kommt Salva dazu. Eigenschaften: mehr Stabilität und Geschwindigkeit (paralleler SIMD-Solver), Flüssigkeiten in 2D und 3D, Body Skin, Inverse Kinematik, keine „Geister-Kollisionen“ (Phantom-Kollisionen an Nähten), besseres Stapeln von Körpern, Physik-Zustand speichern und laden (Serialisierung), lokale und plattformübergreifende Determinisierbarkeit (exakt gleiche Simulation auf mehreren Plattformen; SIMD immer einkompiliert, `enhanced-determinism` immer an).

## Dateien im Repo

- `bin2d/addons/godot-rapier2d/`, `bin3d/addons/godot-rapier3d/` — fertige Add-on-Ordner.
- `src/` — Rust-Quelle (u. a. `bodies/`, `fluids/`, `joints/`, `shapes/`, `servers/`, `rapier_wrapper/`).
- `docs/` — Projektdokumentation; `Cargo.toml` — Rust-Paket; `THIRDPARTY.txt` — Drittanbieter-Lizenzen.

## Einrichten (nur auf Wunsch)

Automatisch (empfohlen): Aus dem offiziellen Godot Asset Store installieren (im Editor AssetLib-Tab) — 2D und 3D sind getrennte Einträge:

- Rapier Physics 2D: https://store.godotengine.org/asset/appsinacup/rapier-physics-2d-fast-version-with-parallel-simd-solver/
- Rapier Physics 3D: https://store.godotengine.org/asset/appsinacup/rapier-physics-3d-fast-version-with-parallel-simd-solver/

Manuell: Neuestes GitHub-Release laden und nur den `addons`-Ordner in den eigenen `addons`-Ordner legen.

Danach aktivieren: Erweiterte Einstellungen → Physik → 2D oder 3D → Physics Engine auf `Rapier2D` bzw. `Rapier3D` stellen.

Jede Dimension liefert eine Export- und eine Editor-Bibliothek; Godot wählt automatisch. Die Editor-Bibliothek bringt eingebaute Klassen-Doku mit.

## Als Rust-Abhängigkeit (nur für eigene GDExtensions)

```toml
[dependencies]
godot-rapier = { git = "https://github.com/appsinacup/godot-rapier-physics.git", tag = "v0.36.2", features = ["single-dim2"] }
```

Feature-Sets der gelieferten Builds: 2D = `single-dim2`, `serde-serialize`, `parallel`, `experimental-threads`, genau ein API-Feature (`api-4-4` … `api-4-7`); 3D analog mit `single-dim3`. Für Web/Emscripten zusätzlich `experimental-wasm` (mit Threads) oder `experimental-wasm-nothreads`. Wer Rapier in eine eigene GDExtension einbaut, muss dessen `ExtensionLibrary`-Init-Stufen weiterleiten (Vorbild im README) und darf das Standalone-Add-on nicht gleichzeitig laden (doppelte Klassenregistrierung).

## Grenzen

- 2D ist ziemlich stabil, 3D fehlen noch Dinge → Fortschritts-Doku prüfen: https://godot.rapier.rs/docs/progress/
- Keine asymmetrischen Kollisionen (A trifft B, aber B nicht A); Kollisionstest ist `(A.layer & B.mask) != 0 || (B.layer & A.mask) != 0` — exakt wie Rapier.
- 2D-`intersect_point` überspringt Objekte mit `input_pickable` aus (Standard bei Physics-Bodies aus); per Projekt-Einstellung `physics/rapier/queries/point_query_honors_pickable` abschaltbar (betrifft dann auch Maus-Picking).
- „Double builds“ müssen manuell gebaut werden.

## Regeln

- Vor einer Empfehlung die Fortschritts-Doku und die konkrete Version prüfen; nichts als fertig behaupten, was dort offen ist.
- Rolle des Add-ons ist ein Engine-Austausch — auf Wunsch des Nutzers einrichten, vorher sagen, dass danach die Haus-Physik ersetzt ist und Tests nötig werden.
- Nicht in Godot 4.3 (Brandung) einplanen. Für C++-Physik oder Godot-Jolt-Verhalten: [Jolt Physics](../extras/JoltPhysics.md) (Extra).
- Doku/Showcase: godot.rapier.rs. Beim Übernehmen von Code: MIT-Hinweis + Pfad mitliefern (Rust-Abhängigkeiten s. `THIRDPARTY.txt`).

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Physik.md und die Doku unter repos/godot-rapier-physics/docs/.
Aufgabe: Prüfe, ob Rapier zu meinem Godot-Projekt passt (Version und Fortschritt für 3D), und erstelle einen Plan, um die Physik-Engine zu testen, ohne bestehende Szenen zu beschädigen. Wenn mein Projekt Godot 4.3 ist, sag klar, dass Rapier nicht passt.
Grenzen: Physik-Engine nur mit meiner ausdrücklichen Freigabe umstellen. Nichts installieren. Nur belegte Angaben aus Vault und Repo.
Ergebnis: Klare Empfehlung, Testplan, Quelle (appsinacup/godot-rapier-physics, Dateipfad, MIT-Lizenz) und offene Risiken.
```
