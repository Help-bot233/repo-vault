---
typ: thema
titel: Wolken — Sunshine Clouds 2
repo: Bonkahe/SunshineClouds2
repo_url: https://github.com/Bonkahe/SunshineClouds2
commit: "a73a80b"
stand: 2026-09-05
lizenz: MIT
godot: "4.4+"
version: 2.7
extra: false
lokal: repos/SunshineClouds2
tags: [welt, wolken, himmel, godot, addon]
aliases: [Wolken, Sunshine Clouds 2]
---

# Wolken — Sunshine Clouds 2

Repo: https://github.com/Bonkahe/SunshineClouds2 · MIT
Add-on-Version 2.7 · Add-on-Ordner: `addons/SunshineClouds2/`
Stand: Commit `a73a80b`, 05.09.2026 · Lokal: `repos/SunshineClouds2` · Quellen-Notiz: [SunshineClouds2](../quellen/SunshineClouds2.md)

> [!info] Auf einen Blick
> - **Was:** Volumetrische Wolken für Godot 4.4+, prozedural oder im Editor bemalbar.
> - **Godot:** 4.4 oder neuer (Demo-Projekt im Repo: 4.6) — nicht für Brandung 4.3.
> - **Einbau:** `addons/SunshineClouds2/` ins Projekt, Plugin aktivieren, `SunshineCloudsDriverGD` in die Szene.

## Was das ist

Ein prozedurales Wolkensystem für Godot 4.4+: vollständig volumetrische Wolken, beliebig weit vom Spieler wegstreckbar, über den Compositor gerendert. Wolken sind komplett prozedural erzeugbar oder direkt im Editor bemalbar — Dichte und Farbe pro Region (mitgeliefert: `CloudsMask.exr`). Stil einstellbar von weich-realistisch bis cartoonig.

Stärken: Auflösungsoptionen mit Upscaling und Tiefenbehandlung (weiche Wolken auch bei niedriger Auflösung, man kann noch durchfliegen), MSAA-Unterstützung, Kompatibilitäts-Slider für Godot-Fog, View-Distance-Discarding (Kamera-Far-Plane kann kürzer sein, ohne die Wolken zu beschneiden), deutlich beschleunigter Compute-Shader, Unterstützung für Apple (Metal) und bessere AMD-Unterstützung seit Version 2.2.

## Einrichten (nur auf Wunsch)

1. Add-on herunterladen (Repo oder Asset Library, Suche „Sunshine Clouds 2“) und nach `res://addons/` kopieren.
2. Aktivieren: Projekt → Projekteinstellungen → Plugins → SunshineClouds2.
3. Einen `SunshineCloudsDriverGD`-Knoten in die Szene setzen.
4. Sicherstellen, dass eine WorldEnvironment vorhanden ist.
5. Im Driver „Generate Clouds Resource“ drücken.
6. Ein DirectionalLight in das Array „Tracked Directional Lights“ des Drivers eintragen.
7. Fertig — Wolken erscheinen; Dichte, Farbe, Stil und Bemalung im Driver/Editor-Tool einstellen.

Tutorials: Beginner-Tutorial und ein 30-minütiges Deep-Dive-Video (Links in der README des Repos).

## Grenzen / bekannt offen

- Bildschirmschatten (screen space shadows) sind noch nicht implementiert; Shadow Cookies werden verfolgt, sobald sie in Godot landen.
- Terrain ist nicht Teil des Add-ons.

## Regeln

- Richte das Add-on nur auf Wunsch des Nutzers ein (Projektänderung) und nur in einem Godot-4.4+-Projekt.
- Lies die Driver-Einstellungen aus dem Repo/Szene, bevor du Werte empfiehlst; keine Werte erfinden.
- Bei Leistungsproblemen zuerst die Auflösungsoptionen und das View-Distance-Discarding prüfen, bevor man am Shader dreht.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Wolken.md und die Add-on-Dateien unter repos/SunshineClouds2/addons/SunshineClouds2/.
Aufgabe: Prüfe, ob Sunshine Clouds 2 (Version 2.7) zu meinem Godot-Projekt passt, und beschreibe Schritt für Schritt, wie ich volumetrische Wolken einrichte (Driver, WorldEnvironment, Licht). Wenn mein Projekt Godot 4.3 ist, sag klar, dass es nicht geht, und nenne die Alternativen.
Grenzen: Nichts installieren oder ändern. Nur belegte Einstellungsnamen aus Vault und Repo verwenden.
Ergebnis: Kurze Anleitung oder klare Absage, Quelle (Bonkahe/SunshineClouds2, Dateipfad, MIT-Lizenz) und was ich prüfen muss.
```
