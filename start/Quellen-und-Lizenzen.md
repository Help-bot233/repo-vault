---
typ: start
titel: Quellen und Lizenzen
tags: [start, lizenz, quelle]
---

# Quellen und Lizenzen

Der Vault enthält eigene Zusammenfassungen. Der Quellcode unter `repos/` und alle Zitate daraus stehen unter der Lizenz des jeweiligen Repos.

## Was bei jeder Übernahme genannt wird

1. **Repo:** Besitzer/Name und Link (z. B. `2Retr0/GodotGrass`, https://github.com/2Retr0/GodotGrass).
2. **Dateipfad:** welche Datei im Repo die Vorlage ist (z. B. `assets/shaders/spatial/grass.gdshader`).
3. **Lizenz:** Name und, wenn vorhanden, Copyright-Zeile (z. B. `MIT, Copyright (c) 2024 Ethan Truong`).
4. **Änderungen:** wenn Code verändert wurde, kurz sagen was (bei MIT/Zlib Pflicht bzw. gute Praxis).

## Vorlage (Deutsch)

```text
Quelle: <Besitzer>/<Repo> (https://github.com/<Besitzer>/<Repo>), Datei <Pfad>, Lizenz <Lizenz> (<Copyright>). Übernommen als Vorlage, geändert: <was>.
```

## Template (English)

```text
Source: <owner>/<repo> (https://github.com/<owner>/<repo>), file <path>, license <license> (<copyright>). Used as a reference; changes: <what>.
```

## Lizenzen der 18 Repos

| Repo | Lizenz | Besonderheit |
|---|---|---|
| GodotGrass | MIT | – |
| GodotOceanWaves | MIT | Drittanbieter: Poly Haven CC0, OTFFT (MIT), Papiere (siehe Repo) |
| SunshineClouds2 | MIT | – |
| Waterways | MIT | – |
| godot_spatial_gardener | MIT | Datei `LICENSE.md` |
| godot-rapier-physics | MIT | Rust-Abhängigkeiten siehe `THIRDPARTY.txt` |
| MifBlender | Add-on MIT, Server eigene Bedingungen | Server gratis nutzbar, unverändert weitergebbar, nicht verkaufen oder verändert veröffentlichen — `LICENSE.txt` lesen |
| blender-skills | MIT | – |
| cosmo_tree_gen | MIT | Datei `LICENSE.md` |
| glsl-studies | MIT | zusätzlich `credit.md` und `THIRD_PARTY_NOTICES.md` beachten |
| godot-ai | MIT | – |
| WickedEngine | MIT | `LICENSE.txt`, Copyright 2026 Turánszki János |
| JoltPhysics | MIT | Copyright 2021 Jorrit Rouwe |
| material-maker | MIT | eingebettete Fremd-Assets können eigene Lizenzen haben (`LICENSE.md`) |
| recastnavigation | Zlib | Copyright 2009 Mikko Mononen (`License.txt`); Änderungen als geändert kennzeichnen |
| ozz-animation | MIT | Copyright 2020 Guillaume Blanc (`LICENSE.md`) |
| Terrain3D | MIT | Copyright 2023–2026 Cory Petkovsek, Roope Palmroos und Mitwirkende (`LICENSE.txt`) |
| Effekseer | MIT + Zusatzlizenzen | zusätzlich `LICENSE_RUNTIME_DIRECTX`, `LICENSE_RUNTIME_VULKAN`, `LICENSE_TOOL` beachten |

## Wichtig

- `repos/` wird **nicht** auf GitHub veröffentlicht (siehe `.gitignore`). Der GitHub-Vault enthält nur Notizen, Regeln und Prompts.
- Keine fremden Codeschnipsel als eigenes Werk ausgeben. Zusammenfassungen sind erlaubt, Quellen bleiben Pflicht.
- Bei Unsicherheit über die Lizenz: Datei im Repo lesen, nicht raten.
