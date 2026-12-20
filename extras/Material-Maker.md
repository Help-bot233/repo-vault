---
typ: extra
titel: Material Maker — prozedurale Texturen
repo: RodZill4/material-maker
repo_url: https://github.com/RodZill4/material-maker
commit: "8ab66fa"
stand: 2026-12-05
lizenz: MIT (LICENSE.md; eingebettete Fremd-Assets können eigene Lizenzen haben)
godot: "– (App auf Godot 4.7)"
version: 1.8
extra: true
lokal: repos/material-maker
tags: [extras, material, textur, pbr]
aliases: [Material Maker, MaterialMaker]
---

# Material Maker — prozedurale Texturen

Repo: https://github.com/RodZill4/material-maker · MIT (Copyright 2018-present Rodolphe Suescun and contributors; `LICENSE.md`)
Version: 1.8 (`config/release="1.8.0.0"` in `project.godot`), App auf Godot 4.7
Stand: Commit `8ab66fa`, 05.12.2026 · Lokal: `repos/material-maker` · Quellen-Notiz: [material-maker](../quellen/material-maker.md)

> [!warning] Extra — nur bei Bedarf
> Eigenständige Desktop-App, kein Laufzeit-Werkzeug und kein Godot-Add-on für eigene Projekte. Nur nutzen, wenn wirklich prozedurale Texturen gebraucht werden.

## Was das ist

Ein eigenständiges Desktop-Werkzeug auf Godot-Basis, um Texturen prozedural zu erzeugen und 3D-Modelle zu bemalen. Die Oberfläche ist ein Node-Graph (Godot `GraphEdit`): Texturen und Pinsel bestehen aus verbundenen Knoten. Materialien werden als PNG-Karten (Albedo, Normal, Roughness, Metall, AO, Height …) plus Engine-Dateien exportiert.

## Wann benutzen

- Du sollst eine kachelbare PBR-Textur oder ein Material prozedural bauen (Holz, Stein, Metall, Mauerwerk, Stoff, Kacheln) und für Godot oder Blender exportieren.
- Du willst Varianten eines Materials erzeugen, ohne jedes Mal neu zu malen.
- Du brauchst eine Vorlage für Materialgraphen.

**Nicht nötig**, wenn eine einfache Oberfläche direkt in Blender ([Form und Zusammenhalt](../blender/Form-und-Zusammenhalt.md)) oder mit einem Godot-Shader entsteht. Es ist kein Laufzeit-Werkzeug: In einem Spiel erzeugt Material Maker nichts.

## Export (aus `material_maker/doc/export.rst`)

- **Blender:** nur PNG/EXR-Bilder; das Material wird in Blender von Hand gebaut (Node Wrangler hilft).
- **Godot:** `.tres`-Datei mit fertigem Material.
- **Unity:** `.mat`-Datei.
- **Unreal Engine 4:** PNGs + `.mm2ue`-Datei mit Anleitung.
- **Unreal Engine 5:** Python-Skript, Texturen und Shader; Skript in Unreals Python-Konsole ausführen.
- **Kommandozeile:** `material_maker --export-material --target <engine> -o <output_path> <input_files>`, engine = `Blender`, `Godot`, `Unity` oder `Unreal`; Wildcards erlaubt (`material_maker/doc/command_line.rst`).

## Aufbau

- `material_maker/` — App (Nodes, Panels, Bibliothek, Beispiele).
- `addons/material_maker/` — Kern und Import-Plugin der App (`.ptex`); nicht als Add-on in ein Spiel kopieren.
- `material_maker/doc/` — Benutzerhandbuch (Sphinx, u. a. `command_line.rst`, `export.rst`).
- `material_maker/examples/` — Beispielprojekte.
- `demo/`, `test/` — Demo- und Testinhalte.

## Benutzung

- App starten: Projektdatei `.ptex` öffnen (Doppelklick oder Kommandozeilenargument).
- Materialgraph bauen: Knoten verbinden, Ausgabe an das Material/Export-Node anschließen, in der 2D- und 3D-Vorschau prüfen.
- Export über das Export-Menü oder die Kommandozeile; Ergebnis im Zielordner prüfen (Normalmap-Format, Auflösung, Kachelung).
- Offline auf dem PC installieren nur, wenn der Nutzer es verlangt (itch.io, Steam, Scoop, Chocolatey, Homebrew – Links in der README).

## Grenzen

- Eigenständige App, keine Bibliothek und kein Godot-Add-on für eigene Projekte.
- Keine Laufzeit-Generierung in Spielen.
- Unreal 4 und Blender brauchen manuelle Schritte; automatische Materialdateien gibt es nur für Godot und Unity.
- Lizenz MIT, sofern in der Datei nicht anders angegeben (`LICENSE.md`); eingebettete Fremd-Assets können eigene Lizenzen haben.

## Regeln

- Nichts installieren, nur weil dieses Repo im Vault liegt.
- Vor Nutzung das Handbuch im Repo oder die README lesen; keine Knotennamen oder Exportformate erfinden.
- Quelle nennen: RodZill4/material-maker, MIT, Dateipfad.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/Material-Maker.md und die Export-Doku unter repos/material-maker/material_maker/doc/.
Aufgabe: Erkläre mir, wie ich mit Material Maker eine kachelbare PBR-Textur für <Material, z. B. verwittertes Holz> baue und als Godot-Material exportiere. Nenne die echten Exportwege und was ich danach im Godot-Material prüfen muss.
Grenzen: Nichts installieren oder herunterladen. Nur belegte Knoten- und Exportnamen aus Vault und Repo. Kein Laufzeit-Werkzeug daraus machen.
Ergebnis: Kurze Anleitung, Quelle (RodZill4/material-maker, Dateipfad, MIT-Lizenz) und offene Punkte.
```
