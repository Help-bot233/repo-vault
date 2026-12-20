---
typ: uebersicht
titel: Weltgenerierung — Übersicht
tags: [welt, uebersicht]
aliases: [Weltgenerierung, Welt]
---

# Weltgenerierung

Sieben Bausteine für eine Insel- oder Küstenwelt. Jede Themendatei nennt Repo, Version, Grenzen und einen fertigen Prompt.

| Thema | Was es kann | Repo | Godot | Notiz |
|---|---|---|---|---|
| Gras | MultiMesh-Gras, Wind, Clumping, Tile-LOD | GodotGrass | 4.3 | [Gras](Gras.md) |
| Bäume | Prozedurale Bäume, Presets, LOD, GLB-Export | Cosmo Tree Gen | 4.6+ | [Bäume](Baeume.md) |
| Ozean | FFT-Wellen, Schaum, Sprühnebel | GodotOceanWaves | 4.3 | [Ozean](Ozean.md) |
| Wolken | Volumetrische Wolken, bemalbar | Sunshine Clouds 2 | 4.4+ | [Wolken](Wolken.md) |
| Flüsse | Fluss-Meshes, Flowmap, Schaum, Buoyant | Waterways | 4.x | [Flüsse](Fluesse.md) |
| Streuen | Pflanzen und Props mit dem Pinsel verteilen | Spatial Gardener | 4.2+ | [Streuen](Streuen.md) |
| Physik | Physik-Server, Flüssigkeiten, Determinismus | Godot Rapier Physics | API 4.4–4.7 | [Physik](Physik.md) |

## Reihenfolge für eine neue Welt

1. Landform und Höhen festlegen.
2. Gras auf die Flächen setzen ([Gras](Gras.md)).
3. Bäume bauen und setzen ([Bäume](Baeume.md)).
4. Pflanzen und Props mit dem Pinsel verteilen ([Streuen](Streuen.md)).
5. Meer ([Ozean](Ozean.md)) und Flüsse ([Flüsse](Fluesse.md)) einsetzen.
6. Himmel und Wolken ([Wolken](Wolken.md)).
7. Physik prüfen oder ersetzen ([Physik](Physik.md)).

## Kombinationen

- **Insel/Meer:** Ozean + Wolken + Streuen + Flüsse + Physik bei Bedarf.
- **Gras und Bäume:** Gras (Godot 4.3) + Bäume (Godot 4.6+). Bäume in einem 4.6-Projekt bauen und als GLB exportieren, oder Godot heben (nur mit Freigabe).
- **Nur Material/Look:** [GLSL-Studien](../shaders/GLSL-Studien.md).
- **Großes Terrain (Extra, nicht Brandung):** [Terrain3D](../extras/Terrain3D.md).

## Wichtig

- **Brandung läuft auf Godot 4.3.** Cosmo Tree Gen (4.6+), Sunshine Clouds 2 (4.4+), Rapier (4.4+), Terrain3D (4.5+) und Godot AI (4.7+) laufen dort nicht einfach mit. Übersicht: [Godot-Versionen](../start/Godot-Versionen.md).
- **Kontakt-Regel:** Für eigene Modelle (Felsen, Props, Boote) gilt [Form und Zusammenhalt](../blender/Form-und-Zusammenhalt.md): jedes Teil sitzt auf einem anderen, nichts schwebt.
- Vor jeder Änderung die vorhandene Datei im Spiel lesen, nicht eine Kopie ändern.
- Nichts installieren oder aktivieren ohne Auftrag. Quelle nennen: Repo, Dateipfad, Lizenz.
