---
typ: uebersicht
titel: Blender — Übersicht
tags: [blender, uebersicht]
aliases: [Blender]
---

# Blender

Drei Bausteine für Blender-Arbeit. Für jedes Modell gilt die Projektregel [Form und Zusammenhalt](Form-und-Zusammenhalt.md).

| Datei | Wofür | Quelle |
|---|---|---|
| [Form und Zusammenhalt](Form-und-Zusammenhalt.md) | Projektregel für jedes Blender-Modell: echte Form, Kontakt, Material, Licht, Kamera | Projektregel |
| [Skill-Paket](Skill-Paket.md) | 95 Blender-Skills mit Referenzen, Produktionsstandards, Godot-Export | arjun988/blender-skills |
| [MifBlender](MifBlender.md) | KI live in einem laufenden Blender steuern (MCP, 737 Werkzeuge) | mifsopo1/MifBlender |

## Reihenfolge

1. **Form** — nur Grau, keine Farbe, kein Material. Jedes Teil muss auf Kontakt sitzen.
2. **Farbe** — jedes Bauteil eine flache Farbe (Zwischenstand).
3. **Material** — Shader und Texturen.
4. **Licht** — Standard ist Abend.
5. **Extras** — Schnee, Regen, Nebel, Moos, Staub.
6. **Kamera** — ganz zuletzt.

## Prüfen

- Zahlcheck (`lowest_z`, `loose_parts`) und Sichtcheck aus mehreren Winkeln: oben, Seite, vorn, Nahaufnahme, unten.
- Kein schwebendes Teil, keine halb versunkene Kiste, keine Laterne neben dem Dach.

## Wann welchen Weg?

- **Modell mit bpy-Skript bauen:** [Form und Zusammenhalt](Form-und-Zusammenhalt.md).
- **Best Practices, Polycount-Budgets, UV, Export:** [Skill-Paket](Skill-Paket.md).
- **Live mit KI im offenen Blender arbeiten:** [MifBlender](MifBlender.md) — nur, wenn der MCP-Server in der KI-App eingerichtet ist.
- **Materialideen:** [GLSL-Studien](../shaders/GLSL-Studien.md) oder [Material Maker](../extras/Material-Maker.md) (Extra).
