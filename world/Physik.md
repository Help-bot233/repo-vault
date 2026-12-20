---
typ: thema
titel: Physik — Godot Rapier Physics
repo: appsinacup/godot-rapier-physics
repo_url: https://github.com/appsinacup/godot-rapier-physics
commit: "1bf1140"
stand: 2026-11-24
lizenz: MIT
godot: "4.4+"
extra: false
lokal: repos/godot-rapier-physics
tags: [welt, physik, godot, addon]
aliases: [Physik, Rapier, Godot Rapier Physics]
---

# Physik — Godot Rapier Physics

Repo: https://github.com/appsinacup/godot-rapier-physics · MIT (`THIRDPARTY.txt` beachten)
Rust-Crate `godot-rapier` 0.7.x · API-Features `api-4-4` bis `api-4-7`
Stand: Commit `1bf1140`, 24.11.2026 · Lokal: `repos/godot-rapier-physics` · Quellen-Notiz: [godot-rapier-physics](../quellen/godot-rapier-physics.md)

> [!info] Auf einen Blick
> - **Was:** 2D-/3D-Physik-Server auf Basis von Rapier für Godot, als Ersatz für Godots eingebaute Physik.
> - **Versionen:** offizielle Releases für Godot 4.4–4.7 — **nicht** für Brandung 4.3.
> - **In Godot:** Jolt Physics ist seit Godot 4.4 eingebaut, ab 4.6 Standard für neue 3D-Projekte. Rapier nur wählen, wenn es einen konkreten Grund gibt.

## Was das ist

Godot-Rapier-Physics integriert die Rust-Physik-Engine Rapier (2D- und 3D-Versionen) in Godot 4 — als vollwertige Alternative zu Godots eingebauter Physik, mit eigenen `*Rapier*`-Nodes und der Möglichkeit, die gesamte Physik umzuschalten. Dazu kommen Dinge, die Godot nicht von Haus aus bietet: echte Flüssigkeitssimulation (2D/3D), mehr Determinismus und Werkzeuge wie Enhanced Internal Edges.

Unterstützte Godot-Versionen laut Repo: Godot 4.4 bis 4.7 (offizielle Releases); Rust-Crate mit Features `api-4-4` … `api-4-7` plus `serde-serialize` und `double-precision`. Hauptsprachen GDScript, Rust, C++; Plattformen u. a. Windows, Linux, macOS, Android, iOS, Web. **Godot 4.3 wird nicht unterstützt** — in Brandung nicht einbaubar.

## Neue Nodes (Überblick)

- **2D:** `RapierControl` (2D bemalbarer Flüssigkeits-Container), `RapierDestructible`, `RapierKinematicCharacterBody`.
- **3D:** `RapierFluid3D` (3D-Flüssigkeit), `RapierControl3D`, `RapierDestructible3D`, `RapierKinematicCharacterBody3D`, `Joint3D`-Varianten.
- **Server:** Die Physik lässt sich über die Projekteinstellungen auf Rapier umschalten (Physik-Server 2D/3D).

## Flüssigkeiten (3D)

- `RapierFluid3D` ist ein Container für Flüssigkeiten im 3D-Raum (Positions-/Geschwindigkeits-Puffer, Dichte, Viskosität, Partikelgröße).
- Einmalige oder kontinuierliche Emission über `RapierFluid3DEmitter` (Emit Once / Emit Continuous, Dichte, Volumen) bzw. die API `RapierFluid3DServer`.
- Anzeige über `RapierFluid3DRenderer` (Partikel-Mesh, Material, Render-Optionen); Kollision mit `RapierFluidCollider3D` (Dichte, Reibung, Volumen).
- Der Liquid-Control-Node arbeitet als „Control“-Körper für Begrenzungen; die Flüssigkeit verteilt sich zwischen Fluid- und Control-Knoten.
- **Grenzen:** 3D-Flüssigkeiten sind als experimentell/neu gekennzeichnet; müssen mit Custom-Builds aktiviert werden. Nicht als fertige Spielmechanik einplanen, ohne es im Projekt zu testen.

## Determinismus und Debug

- Determinismus ist eines der Verkaufsargumente (Cross-Platform-/Cross-Version-Determinismus je nach Betriebssystem/Architektur). Determinismus erfordert, dass dieselbe Build-Konfiguration, dieselbe Plattform, dieselbe Threadanzahl und die gleichen Operationen gelten — sonst nicht garantiert.
- Debugging: Eigenes Debug-Rendering, „enhanced internal edges“ vermeiden Kollisionsfehler zwischen internen Kanten.

## Installation (nur auf Wunsch)

- Releases des Repos laden (für die passende Godot-Version) und das Add-on nach `res://addons/` kopieren; Plattform-Builds werden laut Projekt separat angeboten. Godot 4.4–4.7.
- In bestehenden Projekten vorher Physik-Einstellungen und Szenen prüfen: Umstellung des Physik-Servers ist eine Projektänderung.

## Alternativen

- **Jolt Physics** (Extra, [Jolt Physics](../extras/JoltPhysics.md)): in Godot 4.4 experimentell mitgeliefert, ab 4.6 Standard für neue 3D-Projekte — für die meisten Projekte der naheliegende erste Schritt statt Rapier.
- **Godots eingebaute Physik**: für einfache Fälle völlig ausreichend; ab 4.4 ist Jolt eingebaut.

## Regeln

- Nicht in Godot 4.3 (Brandung) einbauen. Version zuerst prüfen (`project.godot`, Release-Tabelle im Repo).
- Nichts umschalten, was nicht verlangt wurde: Physik-Server-Wechsel nur mit ausdrücklicher Freigabe.
- Nur belegte Node- und Parameter-Namen verwenden; Dateien im Repo lesen, bevor du etwas behauptest.
- Quelle nennen: appsinacup/godot-rapier-physics, Dateipfad, MIT-Lizenz; `THIRDPARTY.txt` bei Weitergabe beachten.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Physik.md und die Add-on-Dateien in repos/godot-rapier-physics.
Aufgabe: Entscheide mit mir, ob Godot Rapier Physics das richtige Physik-Backend für mein Projekt ist (Godot-Version nennen, Anforderungen an Flüssigkeiten, Determinismus, Destructible). Wenn es nur normale Starrkörper sind, vergleiche mit Jolt Physics.
Grenzen: Nichts installieren oder den Physik-Server umschalten, ohne meine Freigabe. Nur belegte Nodes und Parameter aus Vault und Repo.
Ergebnis: Empfehlung mit Begründung, Quelle (appsinacup/godot-rapier-physics, Dateipfad, MIT-Lizenz) und was ich testen muss.
```
