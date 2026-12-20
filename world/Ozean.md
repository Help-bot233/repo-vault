---
typ: thema
titel: Ozean — Godot Ocean Waves
repo: 2Retr0/GodotOceanWaves
repo_url: https://github.com/2Retr0/GodotOceanWaves
commit: "a171446"
stand: 2024-09-27
lizenz: MIT
godot: "4.3"
extra: false
lokal: repos/GodotOceanWaves
tags: [welt, ozean, wasser, godot, shader]
aliases: [Ozean, Meer, GodotOceanWaves]
---

# Ozean — Godot Ocean Waves

Repo: https://github.com/2Retr0/GodotOceanWaves · MIT
Drittanbieter: Poly Haven CC0-Himmel, OTFFT Stockham-Code (MIT), Papiere von Tessendorf/Horvath/Flügge.
Stand: Commit `a171446`, 27.09.2024 · Lokal: `repos/GodotOceanWaves` · Quellen-Notiz: [GodotOceanWaves](../quellen/GodotOceanWaves.md)

> [!info] Auf einen Blick
> - **Was:** Offenes Ozean-Rendering mit FFT-Wellen (Compute-Shader), Schaum, Sprühnebel und Kaskaden.
> - **Godot:** 4.3 Demo-Projekt (Forward+), kein Plug-and-Play-Add-on.
> - **Nicht für:** kleine Teiche oder Flussläufe (dafür [Flüsse](Fluesse.md)).

## Was das ist

Ein offenes Ozean-Rendering-Experiment für Godot. Die Wellen entstehen per inverser Fourier-Transformation eines gerichteten Wellen-Spektrums (FFT auf der GPU über Compute-Shader mit Godots RenderingDevice). Echtzeit-Parameter ändern den Seegang: Windgeschwindigkeit, Wassertiefe und Fetch (Distanz zur Küste) bestimmen das TMA-Spektrum (JONSWAP mit Tiefen-Dämpfung). Richtungsverteilung (Hasselmann/flach gemischt, plus Swell) steuert Wellenrichtung und Längung.

Dazu: Lichtmodell nach dem „Atlas“-GDC-Talk (GGX statt Beckmann), Schaum aus der Jacobian (Schaum wächst linear, zerfällt exponentiell; „foam grow/decay rate“), Meeressprühnebel als `GPUParticles3D` mit eigenem Particle-Shader, der Partikel nur dort zeigt, wo Schaum ist. Mehrere Wellen-Kaskaden (jede mit eigener Kachelgröße und Parametern) gegen Kachel-Wiederholung auf Distanz; Kaskaden lassen sich zur Laufzeit hinzufügen/entfernen, nutzen aber dieselbe Spektral-Texturauflösung.

## Dateien

- `main.tscn`, `main.gd` — Demo-Szene und Steuerung.
- `project.godot` — Godot 4.3, Forward+.
- Compute-Shader und Spektral-Pipeline — als Vorlage für ein eigenes Spiel.
- Parameter-UI über das Add-on `imgui-godot` (im Demo-Projekt enthalten).

## Arbeiten damit

- Das Repo ist ein Demo-Projekt — kein klassisches Plug-and-Play-Add-on. Projekt öffnen, main-Szene ansehen, Parameter ausprobieren; für ein eigenes Spiel die Compute-Pipeline und Shader als Vorbild übernehmen und auf die eigene Szene zuschneiden.
- Wellenzeit kann gedrosselt werden („update rate“), weil Wellenbewegung auch ohne Update pro Frame glatt wirkt — spart GPU-Zeit, kann aber Ruckler in den Frames geben, in denen die Pipeline läuft. Das System versucht Kaskaden zu entzerren (max. eine Kaskade pro Frame, wenn die Framezeit es erlaubt).
- Kaskaden müssen sorgfältig abgestimmt sein (Kachelgrößen, Phasen-Offset), sonst stören sie sich gegenseitig.

## Grenzen

- Für offenen Ozean gedacht, nicht für kleine Teiche oder Flussläufe (dafür [Flüsse](Fluesse.md)).
- Sprühnebel-Dichte wächst nur langsam mit der Partikelzahl, weil Partikel gleichmäßig über der Fläche verteilt und größtenteils verworfen (gecullt) werden.
- Asynchrones Rechnen über lokale RenderingDevices wurde getestet und wegen CPU↔GPU-Transfer-Overhead verworfen.

## Regeln

- Lies die konkrete Shader-/GDScript-Datei, bevor du Aussagen über Parameter machst.
- Spektral-Parameter (Wind, Tiefe, Fetch) sind physikalisch gemeint — nenn sie beim Einstellen auf konkrete Werte mit Begründung, statt willkürlich zu wählen.
- Quelle mitliefern: Bei genutztem Code/Algorithmus Dateipfad + MIT-Hinweis aus dem Repo nennen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann world/Ozean.md und die genannten Shader- und GDScript-Dateien in repos/GodotOceanWaves.
Aufgabe: Erkläre mir die Wellen-Pipeline von GodotOceanWaves (Spektrum, FFT, Kaskaden, Schaum) und plane die Übernahme in mein Godot-4.3-Projekt als Vorlage — mit den konkreten Dateien, die ich kopieren oder nachbauen muss.
Grenzen: Nur belegte Angaben aus Vault und Repo. Nichts ändern oder installieren. Keine Parameter erfinden; Wind, Tiefe und Fetch nur mit Begründung vorschlagen.
Ergebnis: Kurze Schrittliste, Quelle (2Retr0/GodotOceanWaves, Dateipfade, MIT-Lizenz) und offene Punkte.
```
