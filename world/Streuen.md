---
typ: thema
titel: Streuen — Spatial Gardener
repo: dreadpon/godot_spatial_gardener
repo_url: https://github.com/dreadpon/godot_spatial_gardener
commit: "77b822f"
stand: 2025-03-05
lizenz: MIT
godot: "4.2+"
version: 1.4.1
extra: false
lokal: repos/godot_spatial_gardener
tags: [welt, streuen, vegetation, godot, addon]
aliases: [Streuen, Spatial Gardener, Pinsel]
---

# Streuen — Spatial Gardener

Repo: https://github.com/dreadpon/godot_spatial_gardener · MIT (`LICENSE.md`)
Add-on: `addons/dreadpon.spatial_gardener/` (Version 1.4.1)
Stand: Commit `77b822f`, 05.03.2025 · Lokal: `repos/godot_spatial_gardener` · Quellen-Notiz: [godot_spatial_gardener](../quellen/godot_spatial_gardener.md)

> [!info] Auf einen Blick
> - **Was:** Godot-Plugin, um Pflanzen und Requisiten mit einem Pinsel auf beliebige 3D-Oberflächen zu malen.
> - **Godot:** mindestens 4.2 (aktuelle stabile Version) — passt zu Brandung 4.3.
> - **Grenze:** nur Einzelspieler, endliche Szenen; nicht für endlose Welten.

## Was das ist

Ein Godot-Plugin, um Pflanzen und Requisiten mit einem Pinsel auf beliebige 3D-Oberflächen zu malen — in GDScript implementiert. Zweck: natürliche Pflanzenverteilung ohne Heightmap-Zwang und ohne selbst geschriebene Procedural-Platzierung. Verträgt bei sinnvoller Einrichtung tausende Foliage-Instanzen, ohne die FPS zu ruinieren.

## Einrichten (nur auf Wunsch)

1. ZIP aus dem Repo herunterladen (`Code` → Download ZIP).
2. Ordner `addons/dreadpon.spatial_gardener/` nach `res://addons/` des eigenen Projekts kopieren.
3. Aktivieren unter Projekt → Projekteinstellungen → Plugins.
4. Aktuelle stabile Version braucht mindestens Godot v4.2.

Anleitung: Text-Tutorial im Repo (`reference/TUTORIAL_ROOT.md`) und eine Video-Playlist (empfohlen) — Links in der README. Es gibt auch eine fertige Testversion als Windows-Build im Release-Menü des Repos.

## Arbeiten damit

- Pinsel auf Oberflächen (Terrain, Gebäude, Felsen …) setzen: Pflanzen und Props werden an der Oberfläche ausgerichtet naturalistisch verteilt.
- Für große Stückzahlen die Instancing-/Einrichtungsempfehlungen aus dem Tutorial befolgen (Singleplayer-Plugin, am besten für endliche, mittlere Szenen — Plattformspiele, Shooter, Adventure mit handgemachten Levels).

## Grenzen

- Nur Einzelspieler; für sehr große offene Welten nicht gedacht. Für endlose/prozedurale Welten sind andere Verfahren nötig.
- Tests/Test-Szenen im Repo (`testing/`) zeigen Einsatz und Grenzen.

## Regeln

- Etabliere vorher Meshes/Assets (Gras, Bäume, Felsen, Props) — das Plugin platziert nur, es liefert keine Pflanzen mit (die Demos nutzen Fremd-Assets, s. Credits im Repo).
- Lies Tutorial/konkrete Skripte im Repo, bevor du Einstellungsnamen behauptest.
- MIT-Hinweis bei übernommenem Code mitliefern; Branding-Logos des Projekts nicht verändern oder als eigene ausgeben.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Streuen.md, reference/TUTORIAL_ROOT.md und die Plugin-Skripte in repos/godot_spatial_gardener.
Aufgabe: Erkläre mir, wie ich in meinem Godot-4.3-Projekt Spatial Gardener einrichte und mit dem Pinsel Felsen und Büsche auf mein Terrain streue, ohne die FPS zu ruinieren. Nenne die echten Schritte aus dem Tutorial.
Grenzen: Nichts installieren oder im Projekt ändern, bevor ich zustimme. Nur belegte Einstellungsnamen aus Vault und Repo.
Ergebnis: Schrittliste, Quelle (dreadpon/godot_spatial_gardener, Dateipfad, MIT-Lizenz) und was ich im Editor prüfen muss.
```
