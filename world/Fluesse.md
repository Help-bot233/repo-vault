---
typ: thema
titel: Flüsse — Waterways
repo: Arnklit/Waterways
repo_url: https://github.com/Arnklit/Waterways
commit: "cd2e219"
stand: 2022-08-22
lizenz: MIT
godot: "4.x"
version: 0.2.1
extra: false
lokal: repos/Waterways
tags: [welt, fluesse, wasser, godot, addon]
aliases: [Flüsse, Fluss, Waterways]
---

# Flüsse — Waterways

Repo: https://github.com/Arnklit/Waterways · MIT
Add-on: `addons/waterways/` (Version 0.2.1) · Demo: https://github.com/Arnklit/WaterGenGodotDemo
Stand: Commit `cd2e219`, 22.08.2022 · Lokal: `repos/Waterways` · Quellen-Notiz: [Waterways](../quellen/Waterways.md)

> [!info] Auf einen Blick
> - **Was:** Fluss-Meshes mit Flowmap und Schaum-Karte aus Bézier-Kurven, direkt im Godot-Editor gebacken.
> - **Godot:** 4.x (Add-on, `addons/waterways/`). In Brandung 4.3 vor dem Einbau im Projekt prüfen.
> - **Nicht für:** Seen oder Ozean.

## Was das ist

Ein Werkzeug, das Fluss-Meshes samt Flussrichtungs- und Schaum-Karten (Flow-Maps) aus Bézier-Kurven erzeugt — beides wird im Editor in Godot selbst gebaut und gebacken, ohne externes Programm. Kernidee: gute Flowmap-Ergebnisse ohne manuell gemalte oder extern erzeugte Texturen.

## Arbeiten damit

1. Add-on kopieren (`addons/waterways`) und unter Projekt → Projekteinstellungen → Plugins aktivieren.
2. Einen `River`-Knoten in die Szene setzen und den Flussverlauf über die Path-Steuerung formen (Achsen-/Ebenen-Sperren wie in Blender: X/Y/Z, Shift+X/Y/Z für Ebenen, T für lokal; „Snap to Colliders“ legt den Pfad aufs Terrain).
3. Texturen backen: River-Menü → „Generate Flow & Foam Map“. Einstellungen im Inspector: Auflösung, Raycast-Distanz/-Layer (Kollisionskarten), Dilate (Abstands-Feld zu Ufern), Flowmap Blur, Foam Cutoff/Offset/Blur.
4. Optional: „Generate MeshInstance Sibling“ erzeugt eine MeshInstance-Kopie (z. B. für Kollision).
5. Mehrere Flüsse zu einem System verbinden: `WaterSystem`-Knoten → „Generate System Maps“ erzeugt globale Höhen- und Flow-Karten. `Buoyant` als Kind eines RigidBody lässt Objekte auf dem Fluss schwimmen (braucht gültige WaterSystem-Karten); Parameter: Buoyancy Force, Up Correcting Force, Flow Force, Water Resistance.
6. Material: eingebaute Shader `Water` und `Lava` mit vielen Parametern (Albedo/Emission, Transparenz, Flow: Speed, Steepness, Distance, Pressure; Foam: Amount, Steepness, Smoothness; LOD0-Distanz). „Custom Shader“ kopiert den gewählten Shader zum Bearbeiten.

## Eigene Shader

Uniforms mit Präfix `i_` sind vom Werkzeug reserviert und dürfen nicht angepasst werden: `i_lod0_distance`, `i_texture_foam_noise`, `i_flowmap` (RG Flow, B Foam), `i_distmap` (R Distance, B Pressure), `i_valid_flowmap`, `i_uv2_sides`. Eigene Uniforms werden vom Inspector gelesen und nach Präfix sortiert: `albedo_`, `emission_`, `transparency_`, `flow_`, `foam_`, `custom_`. Floats mit „curve“ im Namen werden als Kurve gezeigt; mat4-Uniforms mit „color“ im Namen als Farbverlauf.

## Grenzen

- Nur Flüsse — keine Seen- oder Ozean-Lösung.
- Keine Echtzeit-Reflexionen auf dem Wasser (Godot-SSR geht nicht mit transparenten Objekten).
- Keine Mesh-Displacement/Tessellation in Godot.
- Flüsse verbinden sich nicht miteinander (kein elegantes Verschmelzen/Aufteilen mehrerer Flüsse).

## Regeln

- Lies die konkrete Shader- oder GDScript-Datei, bevor du Parameter benennst.
- Backe Flow-/Foam-Maps nach jeder wesentlichen Formänderung neu — alte Karten zu einem neuen Verlauf sind ein typischer Fehler.
- Quelle mitliefern (MIT-Hinweis + Dateipfad aus dem Repo), wenn Code übernommen wird.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Fluesse.md und die Add-on-Dateien in repos/Waterways.
Aufgabe: Plane einen Flusslauf in meinem Godot-Projekt mit dem Waterways-Add-on: pathbare Einstellungen, Backen der Flow-/Foam-Maps, Materialwahl und optional ein schwimmendes Objekt mit Buoyant. Nenne die echten Menü- und Inspector-Namen.
Grenzen: Nichts installieren oder aktivieren, bevor ich zustimme. Nur belegte Parameter aus Vault und Repo. Vorhandene Szene zuerst lesen.
Ergebnis: Schrittliste, Quelle (Arnklit/Waterways, Dateipfad, MIT-Lizenz), was ich im Editor prüfen muss.
```
