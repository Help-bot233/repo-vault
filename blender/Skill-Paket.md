---
typ: thema
titel: Blender-Skill-Paket
repo: arjun988/blender-skills
repo_url: https://github.com/arjun988/blender-skills
commit: "7b6c2b1"
stand: 2026-12-10
lizenz: MIT
godot: "–"
version: 1.3.0
extra: false
lokal: repos/blender-skills
tags: [blender, skills, mcp, export]
aliases: [Skill-Paket, blender-skills, 95 Skills]
---

# Blender-Skill-Paket

Repo: https://github.com/arjun988/blender-skills · MIT
Version 1.3.0 (10.07.2026), 95 Skills, 175+ Referenzdateien
Stand: Commit `7b6c2b1`, 10.12.2026 · Lokal: `repos/blender-skills` · Quellen-Notiz: [blender-skills](../quellen/blender-skills.md)

> [!info] Auf einen Blick
> - **Was:** 95 Markdown-Anleitungen für Blender, gedacht für Claude Code, Cursor, Codex und Kiro mit Blender-MCP. Kein Add-on, kein ausführbares Plugin.
> - **Einstieg:** `blender-director/SKILL.md` in `repos/blender-skills/.claude/skills/`.
> - **Vorrang:** [Form und Zusammenhalt](Form-und-Zusammenhalt.md) und Projektregeln gehen vor.

## Aufbau

- `.claude/skills/<name>/SKILL.md` — die Anleitung.
- `.claude/skills/<name>/references/` — Unterarten und Details.
- `.claude/skills/references/` — gemeinsame Standards: `asset-pipeline.md`, `naming-conventions.md`, `polycount-budgets.md`, `validation-checklist.md`, `reference-image-match.md`, `mcp-tools.md`, `mcp-integration.md`, `visual-match-checklist.md`, `reference-analysis-template.md`.
- `SKILLS_GUIDE.md` — vollständige Liste, Entscheidungsbäume, Workflow-Ketten.
- `.claude-plugin/`, `.cursor/` — Installation für die jeweiligen Clients.

## So benutzen

1. Bei einer Blender-Aufgabe zuerst `blender-director/SKILL.md` lesen: er plant die Kette und wählt die Spezialisten.
2. Dann die passenden `SKILL.md` lesen, bevor du modellierst. Nur belegte Parameter und Schritte übernehmen.
3. Für Details die `references/` des Skills öffnen, nicht raten.
4. Das Paket nicht in das Brandung-Repo kopieren. Es liegt im Vault und wird bei Bedarf gelesen.

## Wichtige Skills

- `blender-director` — Routing und Produktionsplan.
- `realistic-style` — echte Maße, PBR, High-Poly-zu-Low-Poly, Fotogrammetrie.
- `vegetation-artist` — Bäume, Gras, Blattkarten, Canopy-LODs, Wind-Pivots.
- `prop-artist`, `hard-surface`, `vehicle-artist`, `environment-artist` — Objekte und Umgebung.
- `materials`, `texture-workflow`, `uv-workflow`, `lookdev`, `lighting`, `rendering`, `camera-cinematography`.
- `geometry-nodes`, `procedural-modeling` — prozedurale Systeme.
- `asset-optimization`, `lod-pipeline`, `collision-proxy`, `export-pipeline`, `godot-export`, `qa-review`.
- `scene-assembly`, `set-dressing` — Szenen zusammensetzen.

## Standards aus dem Paket

- 1 Blender-Einheit = 1 m; echte Maße prüfen (Tür 2,03–2,13 m, Auge 1,6–1,7 m, Ziegel 0,065 × 0,215 m).
- Namen: `COL_`, `SM_`, `MAT_`, `T_`, `AN_`, `ARM_`, `GN_`, `CAM_`, `LGT_`, `UCX_`, `FX_`.
- Jede Lieferung: Modell → UV → Material → Lookdev → Optimierung → Export → QA.
- Polycount-Budgets und Validierungscheckliste aus `references/` einhalten.

## MCP

- Das Paket erwartet BlenderMCP (ahujasid/blender-mcp) plus `uv`; Verbindung: Blender > N > BlenderMCP > Connect.
- Wenn kein MCP verbunden ist: die Anleitungen gelten trotzdem, dann per bpy-Skript ausführen. MifBlender ist ein anderer Weg ([MifBlender](MifBlender.md)).
- Nichts installieren, nur weil der Skill es nennt; Installation nur auf Wunsch.

## Grenzen

- Die Qualität hängt am gelesenen Skill; nicht aus dem Gedächtnis zitieren.
- Die 95 Skills sind allgemein, nicht auf Brandung zugeschnitten. [Form und Zusammenhalt](Form-und-Zusammenhalt.md) und die Projektregeln haben Vorrang.
- Lizenz MIT; bei Übernahme Quelle nennen: arjun988/blender-skills, Dateipfad.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann blender/Skill-Paket.md, blender/Form-und-Zusammenhalt.md sowie blender-director/SKILL.md und die passenden Spezialisten-Skills in repos/blender-skills/.claude/skills/.
Aufgabe: Plane und baue <Objekt, z. B. ein Hafenhaus mit Steg> in Blender. Nutze den blender-director für die Skill-Kette und halte die Polycount-Budgets und Namensregeln aus den Referenzen ein. Jedes Teil muss auf Kontakt sitzen.
Grenzen: Kein MCP und kein Add-on installieren, wenn es nicht verbunden ist — dann per bpy-Skript arbeiten. Nur belegte Werte aus Skills und Vault.
Ergebnis: Kurz nennen, welche Skills du gelesen hast, was gebaut wurde, Quellen (arjun988/blender-skills, Dateipfade, MIT-Lizenz) und wie du geprüft hast.
```
