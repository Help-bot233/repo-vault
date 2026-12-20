---
typ: extra
titel: Effekseer — Partikel-Editor und Runtime
repo: effekseer/Effekseer
repo_url: https://github.com/effekseer/Effekseer
commit: "b570008"
stand: 2026-10-30
lizenz: MIT + Zusatzlizenzen (LICENSE_RUNTIME_DIRECTX, LICENSE_RUNTIME_VULKAN, LICENSE_TOOL)
godot: "– (Godot-Plugin ist eigenes Repo)"
version: Tool 1.80.8; master = 1.8 (WIP), Produktion 1.7x
extra: true
lokal: repos/Effekseer
tags: [extras, partikel, vfx, cpp]
aliases: [Effekseer, EffekseerForGodot4]
---

# Effekseer — Partikel-Editor und Runtime

Repo: https://github.com/effekseer/Effekseer · MIT (Copyright 2011 Effekseer Project; zusätzlich `LICENSE_RUNTIME_DIRECTX`, `LICENSE_RUNTIME_VULKAN` und `LICENSE_TOOL` beachten)
Version: `master` ist laut README die Entwicklungsbranch 1.8 (WIP) — nicht für Produktion gedacht; Produktion liegt auf dem Zweig `1.7x`. Letztes Tool-Release auf GitHub: 1.80.8 (30.10.2026)
Stand: Commit `b570008`, 30.10.2026 · Lokal: `repos/Effekseer` · Quellen-Notiz: [Effekseer](../quellen/Effekseer.md)

> [!warning] Extra — nur bei Bedarf
> In Godot zuerst Godots eigene Partikel prüfen (`GPUParticles3D`, `CPUParticles3D`, `ParticleProcessMaterial`). Das ist der Standardweg und braucht kein zusätzliches Plugin.

## Was das ist

Effekseer ist ein Partikel-Effekt-Editor. Effekte werden in der grafischen Oberfläche erstellt, als Effektdateien (`.efkefc`) gespeichert und über Runtimes und Plugins in Anwendungen abgespielt. Zielgruppe sind Spiele; Designer sollen Effekte bearbeiten können, ohne Programmieren zu müssen.

## Wann benutzen

- Ein Effekt soll in Effekseer gebaut und in mehreren Engines oder Plattformen abgespielt werden.
- Du brauchst die C++-Runtime oder die Desktop-Oberfläche für Partikel.
- Du willst Partikeleffekte (Feuer, Explosionen, Magie, Funken) ohne Code erzeugen.

**Nicht benutzen**, wenn Godot-eigene Partikel reichen.

## Aufbau

- `Tool/` — Effekseer-Editor.
- `Dev/Cpp/` — C++-Runtime.
- `Examples/`, `Resource/`, `ResourceData/`, `TestData/` — Beispiele, Ressourcen, Testdaten.
- `docs/` — Anleitungen, u. a. `Development/HowToBuild.md`, `Development/Design.md`, `Development/CodeOverview.md`, `Roadmap_En.md`.
- `build.py`, `CMakeLists.txt` — Build.
- Natives Effektformat: `.efkefc`.

## Plattformen und Ausgaben (aus der README)

- Grafik-Backends: DirectX9, DirectX11, DirectX12, Metal, Vulkan, OpenGL, WebGL.
- Integrationen: Unity, GodotEngine, UnrealEngine, DX Library, Cocos2d-x, Konsolen (Kontakt per E-Mail).
- Getrennte Repos: `effekseer/EffekseerForUnity`, `effekseer/EffekseerForUE`, `effekseer/EffekseerForGodot3`, `effekseer/EffekseerForGodot4`, `effekseer/EffekseerForCocos2d-x`, `effekseer/EffekseerForDXLib`.

## Godot-Bezug

- Das Godot-4-Plugin ist ein eigenes Repo: https://github.com/effekseer/EffekseerForGodot4 (GDExtension). Hilfe: https://effekseer.github.io/Help_Godot/v4/en/index.html
- Die Plugin-Versionen haben unterschiedliche Godot-Mindestversionen. Die Hilfe nennt für Plugin 1.80.2: „godot-cpp auf 4.6 aktualisiert, läuft nicht mehr mit älteren Versionen als Godot 4.6“; ältere Plugin-Reihen (1.70e) brauchten mindestens Godot 4.4. Brandung (Godot 4.3) ist damit nicht ohne Prüfung oder ältere Version kompatibel.
- Einbau nur auf Wunsch: Plugin-ZIP laden, `addons`-Ordner ins Projekt kopieren, unter Projekteinstellungen → Plugins „Effekseer for Godot“ aktivieren; Effektdateien und Texturen ins Projekt kopieren. Vorher die passende Plugin-Version zu Godots Version auswählen.

## Grenzen

- Der Editor und die C++-Runtime sind kein Godot-Add-on; das Plugin liegt im getrennten Repo.
- `master` ist WIP (1.8); für Produktion den `1.7x`-Zweig bzw. ein Release verwenden.
- Mehrere Lizenzen im Repo: neben MIT auch `LICENSE_RUNTIME_DIRECTX`, `LICENSE_RUNTIME_VULKAN`, `LICENSE_TOOL`; vor Übernahme die passende Datei lesen.
- Plugin und Tool müssen versionsmäßig zusammenpassen (Effektdateien/Runtime).
- Keine Aussage über Performance ohne Test im Zielprojekt.

## Regeln

- In Godot zuerst Bordmittel empfehlen; Effekseer nur, wenn der Nutzer es verlangt oder ein Effekt aus Effekseer vorliegt.
- Nichts installieren oder herunterladen, nur weil das Repo im Vault liegt.
- Quellen und Lizenz nennen: effekseer/Effekseer (MIT bzw. genannte Lizenzdatei), Dateipfad; Plugin: effekseer/EffekseerForGodot4.
- Keine Versionsnummern schätzen; in Releases und README prüfen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann extras/Effekseer.md und die README/Doku in repos/Effekseer.
Aufgabe: Prüfe zuerst, ob Godots eigene Partikel (GPUParticles3D) für <Effekt, z. B. Lagerfeuer mit Funken> reichen. Wenn nicht: Erkläre, wie ich den Effekt in Effekseer baue und mit welcher Plugin-Version ich ihn in meiner Godot-Version (4.3 Brandung oder neuer) abspielen kann.
Grenzen: Nichts installieren oder herunterladen. Keine Versionen schätzen; in Repo und Hilfe prüfen. Quellen und Lizenz nennen.
Ergebnis: Empfehlung (Bordmittel oder Effekseer), kurze Anleitung, Quelle (effekseer/Effekseer, Dateipfad, Lizenz) und offene Punkte.
```
