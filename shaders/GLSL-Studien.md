---
typ: thema
titel: GLSL Studies — Shader-Vorlagen
repo: gokayfem/glsl-studies
repo_url: https://github.com/gokayfem/glsl-studies
commit: "fbd8580"
stand: 2026-12-14
lizenz: MIT (siehe LICENSE und credit.md)
godot: "–"
extra: false
lokal: repos/glsl-studies
tags: [shader, glsl, material, textur]
aliases: [GLSL-Studien, GLSL Studies, Shader-Vorlagen]
---

# GLSL Studies — Shader-Vorlagen

Repo: https://github.com/gokayfem/glsl-studies · MIT (siehe `LICENSE`, `credit.md` und `THIRD_PARTY_NOTICES.md` im Repo)
Stand: Commit `fbd8580`, 14.12.2026 · Lokal: `repos/glsl-studies` · Quellen-Notiz: [glsl-studies](../quellen/glsl-studies.md)

> [!info] Auf einen Blick
> - **Was:** 653 Studien in 44 Sammlungen plus 347 „Shader Skills“-Showcases — zusammen 1.000 animierte Studien für GLSL ES 3.00 (WebGL2).
> - **Aufbau:** jede Studie besteht aus Shader-Quelltext (`.glsl`) und einer gerenderten Vorschau; die Originalsammlungen bieten zusätzlich 640×480-Wiedergabe.
> - **Für Godot/Blender:** Idee und Mathematik übernehmen und in die Zielsprache portieren, nicht blind kopieren.

## So nutzt du sie

1. Passende Sammlung im Repo suchen (z. B. `terrain/` für Landschaft, `fur/` für Fell, `materials/` für Holz-Endgrain, Opal, Seifenfilm, Damaststahl, `wear/` für Abnutzung, `liquids/` und `ice/` für Wasser und Eis).
2. In der Sammlungs-README die Studie mit Vorschau wählen und die `.glsl`-Datei öffnen (`lib/` für Bibliotheks-Studien, `animated/` für animierte Versionen). Vorgeschaltete Hilfsdateien aus `common/` mit einbeziehen, wenn die Studie welche referenziert.
3. Die Idee und die Mathematik übernehmen, nicht blind kopieren: GLSL ES 3.00 (WebGL2) ist nicht dieselbe Sprache wie Godot-Shading-Language oder Blender-Shader-Nodes. Portiere den Algorithmus (Noise, Muster, Masken) in die Zielsprache und prüfe das Ergebnis im Render.
4. Quelle nennen: Bei übernommener Idee oder Code den Dateipfad aus dem Repo angeben (MIT verlangt den Lizenz-/Copyright-Hinweis; Details in `credit.md` und `THIRD_PARTY_NOTICES.md`).

## Sammlungen (Ordner im Repo)

`mechanical`, `sculpt`, `materials`, `fur`, `fibres`, `leaves`, `terrain`, `volumes`, `interfaces`, `construction`, `textiles`, `wear`, `liquids`, `ice`, `plants`, `animal`, `minerals`, `print`, `optics`, `deformation`, `skin`, `ceramics`, `food`, `granular`, `thermal`, `metals`, `foams`, `electronics`, `fungi_marine`, `urban`, `vfx_palette`, `vfx_stylized`, `vfx_realistic`, `vfx_animated`, `microscopic`, `collective`, `growth`, `locomotion`, `fluids`, `everyday`, `astronomy`, `resonance`, `memory`, `coupled`, `showcases`.

## Typische Einsätze

- Prozedurale Textur oder Oberfläche für ein Spielmaterial entwerfen (Holz, Stein, Metall, Stoff, Haut, Fell, Blätter).
- Effekt wie Wasser, Lava, Nebel, Regen, Feuer oder Glühen als Fragment-Shader bauen.
- In Blender: Musteridee aus einer Studie in Nodes nachbauen (Noise-/Voronoi-/Wave-Masken, Color Ramp, Bump) statt den GLSL-Code zu übernehmen.
- In Godot: Algorithmus in einen Godot-Shader übertragen (Uniformen und Built-ins anpassen, Syntax prüfen).

## Regeln

- Lies immer die konkrete `.glsl`-Datei, bevor du Aussagen über eine Studie machst. Die Vorschau allein reicht nicht.
- Erfinde keine Studien-Dateinamen. Wenn eine gesuchte Studie nicht existiert, sag das und schlage die nächstpassende Sammlung vor.
- Nichts aus dem Repo als eigenes Werk ausgeben. MIT-Hinweis und Link zur Studie mitliefern.
- Richte keine WebGL-Seite ein, wenn nur der Algorithmus gebraucht wird.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann shaders/GLSL-Studien.md und die README der passenden Sammlung in repos/glsl-studies/.
Aufgabe: Finde in repos/glsl-studies eine Studie für <Material oder Effekt, z. B. nasses Holz oder Seifenblasen>, lies die .glsl-Datei und beschreibe die Idee so, dass ich sie als Godot-Shader (oder Blender-Nodes) nachbauen kann. Wenn nichts passt, sag es und nenne die nächstbeste Sammlung.
Grenzen: Nur echte Dateien und Studien aus dem Repo nennen. Nichts als eigenes Werk ausgeben, keine WebGL-Seite einrichten.
Ergebnis: Studie mit Repo-Dateipfad, kurze Portier-Anleitung, Quelle (gokayfem/glsl-studies, Dateipfad, MIT-Lizenz).
```
