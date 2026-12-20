---
typ: start
titel: Blender — Form und Zusammenhalt
tags: [blender, regel, modell]
aliases: [Form und Zusammenhalt, realism, Kontakt-Regel]
---

# Blender — Form und Zusammenhalt

Diese Regeln gelten für jedes Blender-Modell. Ziel: eine echte Form, kein zusammengesteckter Bausatz. Die Beispiele (Hütte, Schiff, Weihnachtsmarkt) zeigen nur die Methode, nie das Material oder die Form für ein anderes Objekt.

> [!important] Projektregel
> Jedes Teil muss auf Kontakt sitzen: kein schwebendes Dach, keine Laterne neben dem Dach, keine halb versunkene Kiste. Bei gewölbten Flächen die echte Höhe an der Stelle (x, y) ausrechnen, nicht eine feste Höhe setzen. Nach dem Bau aus mehreren Winkeln rendern und prüfen.

Verwandt: [Skill-Paket](Skill-Paket.md) (95 Skills, Standards) · [MifBlender](MifBlender.md) (KI live in Blender) · Blender-Übersicht: [00-Uebersicht](00-Uebersicht.md)

## Feste Reihenfolge

1. **Form** — nur Grau, keine Farbe, kein Material.
2. **Farbe** — jedes Bauteil eine flache Farbe. Zwischenstand, nie Endergebnis.
3. **Material** — Shader und Texturen.
4. **Licht** — Standard ist Abend.
5. **Extras** — Schnee, Regen, Nebel, Moos, Staub.
6. **Kamera** — ganz zuletzt.

Formfehler fallen in Grau auf. Materialien wirken erst unter Licht. Wetter liegt über dem fertigen Modell.

## Form

- Ein Objekt aus EINER Grundform ausformen, nicht aus vielen Würfeln, Kugeln oder Zylindern zusammenkleben.
- Vorher die echten Bauteile auflisten: Was trägt was? Worauf liegt was?
- Fläche für Fläche bauen, von grob nach fein.
- Mit `bmesh` arbeiten: `bmesh.ops.extrude_face_region`, `bmesh.ops.subdivide_edges`, `bmesh.ops.bisect_plane`.
- Organisch: Subdivision Surface 1–2 + Shade Smooth. Harte Kanten: Bevel oder Edge Crease.
- Symmetrie: Mirror-Modifier.
- Echte Maße: Mensch 1,75 m; Tür 2 m hoch, 0,9 m breit; Tisch 0,75 m hoch.
- Jedes Bauteil eine eigene Funktion (`build_hull()`, `build_deck()`, `build_mast()`).
- Skalierung und Rotation vor dem Texturieren anwenden.
- Materialien per Python mit `use_nodes = True` bauen.

## Zusammenhalt (Pflicht)

1. **Wachsen statt stecken.** Dach aus der Wandoberkante, Ast aus dem Stamm, Arm aus der Schulter. Extrude, Bridge (`bmesh.ops.bridge_loops`), Loop Cuts.
2. **Überlappung.** Feste Verbindungen durchdringen sich 1–2 cm (große Bauten 3–5 cm). Reine Berührung ist verboten, Luft auch.
3. **Tragende Kette.** Boden → Fundament → Wand → Balken → Dach → First. Jedes Glied stützt das nächste.
4. **Kleinteile hängen an etwas.** Seil an Ring oder Öse, Nagel im Brett, Lampe am Kabel, Fahne am Mast.
5. **Öffnungen statt Auflagen.** Fenster, Tür, Rad, Luke bekommen eine echte Öffnung oder Vertiefung.
6. **Join ist kein Verschmelzen.** Erst `bmesh.ops.remove_doubles` (1 mm) an den Nähten, bei Bedarf Boolean Union.
7. **Prüfen, nicht hoffen.** Zahlcheck und Sichtcheck nach dem Zusammenbau.

## Zahlcheck

```python
import bpy, bmesh
from mathutils import kdtree

def lowest_z(ob):
    return min((ob.matrix_world @ v.co).z for v in ob.data.vertices)

def loose_parts(ob, tol=0.02, step=4):
    bm = bmesh.new(); bm.from_mesh(ob.data)
    seen, groups = set(), []
    for v in bm.verts:
        if v in seen: continue
        stack, pts = [v], []
        seen.add(v)
        while stack:
            c = stack.pop(); pts.append(c.co.copy())
            for e in c.link_edges:
                o = e.other_vert(c)
                if o not in seen:
                    seen.add(o); stack.append(o)
        groups.append(pts)
    bm.free()
    if len(groups) < 2:
        return []
    trees = []
    for pts in groups:
        t = kdtree.KDTree(len(pts))
        for i, p in enumerate(pts):
            t.insert(p, i)
        t.balance(); trees.append(t)
    loose = []
    for i, pts in enumerate(groups):
        nearest = min(trees[j].find(p)[2]
                      for p in pts[::step]
                      for j in range(len(trees)) if j != i)
        if nearest > tol:
            loose.append((i, len(pts), round(nearest, 3)))
    return loose
```

- `lowest_z(ob)` muss bei Bodenkontakt zwischen -0,001 und 0,001 liegen.
- `loose_parts(ob)` muss leer sein. Toleranz: 0,005 bei kleinen Objekten, 0,05 bei großen.

## Sichtcheck

- Von vorn, Seite, schräg oben und unten rendern. Von unten sieht man schwebende Teile.
- Jeden Übergang in der Nahaufnahme prüfen: Naht? Steckt das Teil im anderen?
- Silhouette gegen das Licht: Lücken fallen als helle Spalte auf.
- Einmal ohne Boden rendern.

## Typische Fehler

| Fehler | Ursache | Fix |
|---|---|---|
| Sichtbare Naht | nur Berührung | 1–2 cm überlappen oder Bridge |
| Teil schwebt | Auflage fehlt | Balken, Konsole, Sockel, Kabel, Seil bauen |
| Teil steckt schief | Öffnung fehlt | Öffnung ausschneiden, Teil einsetzen |
| Flackern | zwei Flächen auf gleicher Höhe | Überlappung ändern oder Fläche löschen |
| Wirkt wie Bausatz | zu viele eigene Objekte | aus dem Nachbarn extrudieren, Join + Merge |
| Pfosten neben Balken | Augenmaß | aus derselben Kante bauen, bis in den Balken verlängern |

## Farben

- Nie reine Sättigung. Jedes Material bekommt mindestens drei Töne: Grund, hell, dunkel.
- Warm und kühl mischen. Eine Szene nur aus einer Farbfamilie wirkt flach.
- Werte im Principled BSDF sind linear; dunkel beginnen.

| Material | Grund | Hell | Dunkel |
|---|---|---|---|
| Helles Holz | #B88A56 | #D2A872 | #7A5530 |
| Dunkles Holz | #6B4A2E | #8C6642 | #3A2818 |
| Verwittertes Holz | #8A7B6A | #A89A88 | #5A4E42 |
| Stein | #7D7F82 | #A0A2A5 | #4B4D50 |
| Ziegel | #9C4A38 | #B86350 | #632F24 |
| Rost/Eisen | #6E4B3A | #9A6B4F | #3A2A22 |
| Gras | #5C7A3A | #7C9A52 | #3A5024 |
| Laub | #4A6B32 | #6E8C48 | #2E4520 |
| Erde | #5A4632 | #7A6048 | #3A2C1E |
| Haut hell | #E0AC91 | #F0C8B0 | #B07858 |
| Leinen | #C8B89A | #DDD0B6 | #8E7F66 |
| Stahl | #8E9296 | #B6BABD | #5A5E62 |
| Gold | #C9A24B | #E4C877 | #8A6C28 |
| Wasser | #3E6E7C | #6A9AA6 | #1F4452 |
| Schnee | #E8EEF2 | #FFFFFF | #B8C4CE |

## Material

- Immer Principled BSDF.
- Base Color: Noise + Color Ramp, nie eine einzige Farbe.
- Roughness: zweite Noise oder Voronoi über Color Ramp. Holz 0,5–0,8; Stein 0,7–0,9; Haut 0,4–0,6; Stoff 0,8–1,0; Stahl poliert 0,1–0,25.
- Metallic: nur 0 oder 1. Rost auf Metall ist Metallic 0.
- Bump: dieselbe Struktur, Stärke 0,1–0,5.
- Abnutzung: Kanten heller, Ritzen dunkler, Schmutz in Fugen.
- Texturen in echter Größe; mehrere Ebenen; sichtbare Wiederholung vermeiden.
- Albedo sRGB; Roughness, Metallic, Normal, Displacement, AO Non-Color.
- Holz: Wave (Bands, Scale 3–8, Distortion 2–6) + Noise, Maserung längs.
- Metall: Metallic 1, Kratzer in der Roughness, Rost als zweites Material über Noise-Maske.
- Stein: Voronoi × Noise, starker Bump, Risse als dunkle Linien.
- Stoff: feines Gewebe als Bump, Sheen 0,3–0,8.
- Glas: Transmission 1, Roughness 0–0,05, IOR 1,45.
- Haut: leichtes Subsurface, Poren als feines Bump.

## Licht

- Drei-Punkt-Licht: warmes Hauptlicht, kühles Fülllicht, Gegenlicht.
- Himmel oder HDRI als Umgebungslicht.
- Abend als Standard: tiefe warme Sonne oder blaue Stunde, kühle Schatten, warme Lichtquellen.
- Cycles mit Denoising für das Finale, EEVEE für die Vorschau.
- AgX oder Filmic, leichter Kontrast.
- Ein Boden unter dem Objekt.

## Extras

- Schnee: Maske auf nach oben zeigende Flächen (Normale Z), unregelmäßiger Rand per Noise.
- Regen: nasse Flächen (Roughness runter), Pfützen in Senken.
- Nebel: Principled Volume mit kleiner Dichte.
- Moos und Staub: Maske über Normale oder AO, in Fugen und Übergängen.

## Kamera

- 35–50 mm, leichter schräger Blick, Hauptobjekt im Fokus.
- Leichte Tiefenunschärfe, Lichter als weiche Punkte.
- Vignette optional.
- Erst nach Licht, Extras und Material rendern.

## Szene

- Requisiten stehen auf einer Fläche oder hängen an einer Schnur.
- Figuren berühren, was sie halten: Hand am Griff, Fuß auf der Stufe.
- Abstände bewusst: mindestens 5 cm Luft, wo sich Dinge nicht berühren sollen.
- Von oben und von der Seite prüfen: Gibt es Lücken in der Kette Boden → Objekt → Aufbau?

## 3D-Kontakt (Projektregel)

- Kein schwebendes Dach, keine Laterne neben dem Dach, keine halb versunkene Kiste.
- Bei gewölbten Flächen (Deck, Dach) die echte Höhe an der Stelle (x, y) ausrechnen, keine feste Höhe setzen.
- Nach dem Bau aus mehreren Winkeln rendern: oben, Seite, vorn, Nahaufnahme. Jedes Teil muss Kontakt haben.

## Checkliste

1. Die Form hat Dicke, Überstand und Kanten-Fase schon im grauen Schritt.
2. Jedes Teil hängt an einem anderen: Auflage, Öffnung, Naht oder Befestigung.
3. Es gibt Props, die erzählen, wofür das Objekt da ist.
4. Jedes Material hat Farbvariation, variierende Roughness und Bump.
5. Lichtquellen im Bild leuchten per Emission und werfen Licht.
6. Warm-Kalt-Kontrast im Licht.
7. Wetter liegt als Schicht auf dem fertigen Modell.
8. Tiefenunschärfe und Bloom kommen zuletzt.

## Regeln

- Zahlcheck und Sichtcheck gehören zu jedem Modell; nichts als fertig melden, was nicht gerendert und geprüft wurde.
- Für Details zu UV, Polycount-Budgets, Export: [Skill-Paket](Skill-Paket.md).
- Projektspezifische Maße (z. B. Brandung) haben Vorrang, wenn der Nutzer sie nennt.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann blender/Form-und-Zusammenhalt.md.
Aufgabe: Baue mir in Blender per bpy-Skript ein <Objekt, z. B. eine Hütte auf Stelzen> nach der Reihenfolge Form -> Farbe -> Material -> Licht -> Extras -> Kamera. Jedes Teil muss auf Kontakt sitzen, nichts darf schweben oder halb versinken.
Pflicht: Zahlcheck (lowest_z, loose_parts) ausführen und aus mehreren Winkeln rendern (oben, Seite, vorn, Nahaufnahme, unten). Wenn möglich, das Skill-Paket unter blender/Skill-Paket.md für Standards nutzen.
Ergebnis: Kurz nennen, was gebaut wurde, wo das Skript und die Renderbilder liegen, Ergebnis der Checks und was du nicht prüfen konntest.
```
