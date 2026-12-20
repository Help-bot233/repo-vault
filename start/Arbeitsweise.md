---
typ: start
titel: Arbeitsweise
tags: [start, regeln]
---

# Arbeitsweise

So läuft eine Aufgabe mit dem Vault ab — für Menschen und KIs gleich.

## Ablauf

1. **Auftrag lesen.** Was soll gebaut, geprüft oder erklärt werden? Welches Projekt, welche Engine-Version?
2. **Route suchen.** [INDEX.md](../INDEX.md): Zeile für die Aufgabe. Keine passende Zeile? Sagen, dass der Vault die Aufgabe nicht abdeckt.
3. **Themendatei lesen.** Vollständig. Danach bei Bedarf die genannte Datei im Klon unter `repos/<Name>/` öffnen.
4. **Plan nennen.** In einem Satz: welche Datei im Zielprojekt geändert wird und wie geprüft wird.
5. **Umsetzen.** Immer die echte Datei im Zielprojekt ändern, nie eine Kopie im Vault. Nichts installieren oder aktivieren, was nicht verlangt wurde.
6. **Prüfen.** Build, Test oder Sichtprüfung. Ergebnis ehrlich nennen, auch wenn ein Check nicht lief.
7. **Melden.** Kurz und einheitlich (siehe unten).

## Ergebnisformat

```text
Gemacht: <was geändert wurde, ein Satz>
Quelle: <Repo, Dateipfad, Lizenz>
Geprüft: <Check und Ergebnis; was nicht geprüft wurde>
Offen: <fehlende Infos oder nächste Schritte>
```

## Wenn etwas nicht passt

| Fall | Verhalten |
|---|---|
| Keine Zeile in `INDEX.md` passt | Sagen, dass der Vault die Aufgabe nicht abdeckt. Keine Lösung erfinden. |
| Vault und Repo widersprechen sich | Das Repo (echter Code) gewinnt. Widerspruch melden und die Themendatei noch am selben Tag korrigieren. |
| Version passt nicht (z. B. Brandung 4.3 vs. Add-on 4.6+) | Nicht einbauen. Wege nennen: eigenes Projekt, Export (z. B. GLB), oder Godot heben — nur mit Freigabe. |
| Etwas fehlt im Vault | Sagen, was fehlt. Nach dem Klären Datei ergänzen ([Pflege](Pflege.md)). |
| KI soll ein Extra nutzen | Erst prüfen, ob der Standardweg reicht. Extra nur mit Begründung vorschlagen. |

## Leitplanken

- **Nichts erfinden:** Parameter, Pfade, Versionen, Dateinamen nur aus Vault oder Repo.
- **Keine ungefragten Änderungen:** kein Add-on aktivieren, keine Engine wechseln, keine Projektdatei umbauen.
- **`repos/` nur lesen:** fremder Code, nicht ändern und nicht committen.
- **Keine Secrets:** Tokens, Schlüssel, Passwörter nie in Dateien, Commits oder Chat.
- **Projektregeln haben Vorrang:** z. B. „jedes Teil muss auf Kontakt sitzen“ in [Form und Zusammenhalt](../blender/Form-und-Zusammenhalt.md).
- **Quelle nennen:** siehe [Quellen und Lizenzen](Quellen-und-Lizenzen.md).
