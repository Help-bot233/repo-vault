---
typ: thema
titel: MifBlender — KI live in Blender
repo: mifsopo1/MifBlender
repo_url: https://github.com/mifsopo1/MifBlender
commit: "08e091d"
stand: 2026-12-11
lizenz: Add-on MIT; Server eigene Lizenz
godot: "–"
version: 1.5.5
extra: false
lokal: repos/MifBlender
tags: [blender, mcp, ki, addon]
aliases: [MifBlender, MifBridge]
---

# MifBlender — KI live in Blender

Repo: https://github.com/mifsopo1/MifBlender
Lizenz: Add-on MIT; MCP-Server eigene Lizenz (gratis, kein Open Source); Blender-Buch CC BY-NC-ND 4.0 — Details in `LICENSE.txt` im Repo.
Version 1.5.5 (laut `LICENSE.txt` im Repo) · Stand: Commit `08e091d`, 11.12.2026 · Lokal: `repos/MifBlender` · Quellen-Notiz: [MifBlender](../quellen/MifBlender.md)

> [!info] Auf einen Blick
> - **Was:** Verbindet eine KI-App (Claude Code, Codex, Cursor und andere MCP-Clients) mit einem **laufenden** Blender. 737 typisierte Werkzeuge (`bl_*`).
> - **Voraussetzung:** Blender 3.6 bis 5.3, Windows oder macOS, MCP-Client, `uv`.
> - **Einrichten nur auf Wunsch:** Das Setup ändert Client-Konfigurationen.

## Was das ist

MifBlender verbindet eine KI-App mit einem **laufenden** Blender. Es gibt 737 typisierte Werkzeuge (`bl_*`): Modellieren, Skulptieren, Materialien und UVs, Rigging, Animation, Simulation, Rendern und Compositing sowie Mesh-Prüfungen.

Jeder Aufruf wird geprüft und danach zurückgelesen. Jeder Aufruf ist ein Undo-Schritt. Die KI kann sich das Ergebnis als Bild ansehen und ein Render gegen ein Referenzbild vergleichen (`bl_compare_to_reference`).

Voraussetzungen: Blender 3.6 bis 5.3, Windows (getestet) oder macOS (von einem Beitragenden getestet), Linux ungetestet. Alles läuft lokal: Das Add-on hört nur auf `127.0.0.1`, Standard-Port 8792, mit eigenem Token.

## Einrichten (nur auf Wunsch des Nutzers)

Ohne installiertes `uv` zuerst uv installieren.

```bash
uvx mifblender-mcp setup
# oder: pip install mifblender-mcp, dann: mifblender-mcp setup
```

Bei geschlossenem Blender ausführen. Das Setup findet Blender und KI-Apps, zeigt den Plan und fragt vor jeder Änderung. Optionen: `--dry-run`, `--check`, `--upgrade`, `--uninstall`, `--no-addon`, `--no-clients`.

Danach die KI-App komplett beenden und neu starten (auch Tray-Symbol unter Windows), Blender öffnen und z. B. bitten: „Rufe bl_status auf, dann füge einen abgerundeten Würfel mit gebürstetem Metall hinzu und rendere eine Vorschau.“

Manuell: ZIP aus dem neuesten Release unverändert in Blender installieren (Bearbeiten > Einstellungen > Add-ons > Install from Disk), Add-on aktivieren, im 3D-Viewport `N` drücken, Tab „MifBridge“ muss „Listening“ mit Port zeigen. Client dann per `uvx mifblender-mcp setup --no-addon` verbinden.

## Verbinden

- **Claude Code:** `claude mcp add --scope user mifblender -- uvx mifblender-mcp`
- **Claude Desktop:** Eintrag `mifblender` mit `command: uvx`, `args: ["mifblender-mcp"]` in `claude_desktop_config.json`
- **Cursor:** derselbe Eintrag in `~/.cursor/mcp.json`
- **Andere MCP-Clients:** `uvx mifblender-mcp` als stdio-Server starten.

Werkzeuge, die `execute_blender_code` heißen, gehören zu einem anderen Blender-Anschluss, nicht zu MifBlender.

## Arbeiten damit

- Standard (`lean`) lädt nur `find_tools`, `mif_call` und `run_python` und sucht den Rest bei Bedarf. Für alle 737 Werkzeuge `MIF_TOOL_PACKS=blender` setzen (33 Pakete, auch einzeln benennbar).
- Zuerst `bl_status` aufrufen, um Verbindung und Blender-Version zu prüfen.
- Für die Modellqualität gilt [Form und Zusammenhalt](Form-und-Zusammenhalt.md): erst die echte Form, dann Farbe, Material, Licht, Extras, Kamera — und jeder Teil muss auf Kontakt sitzen.
- Ergebnis nach jedem Schritt als Bild zurückholen und gegen das echte Vorbild prüfen.

## Sicherheit

- `run_python` ist standardmäßig an und führt beliebiges Python in Blender aus. Wenn das nicht gewollt ist, im Add-on „Allow run_python“ deaktivieren.
- Generative Werkzeuge (`bl_gen_*`) senden Prompts nur an ein selbst betriebenes ComfyUI und tun ohne eines nichts. Abschaltbar mit `MIF_GENERATIVE=off`.
- Hinweise auf ein Schwesterprodukt („alsoInMifBridge“) abschaltbar mit `MIF_HINTS=off`.
- Token liegt in `~/.mifbridge/blender_token` und wird vom Add-on geschrieben. Token nie in Chat, Commits oder sichtbare Dateien kopieren.
- Bekannt: Unter Blender 5.3.0 stürzte eine sehr lange Sitzung mit jeder Operation nacheinander in Blenders Rigid-Body-Code bei einem Frame-Wechsel ab. Einzelne Operationen und Suiten laufen.

## Grenzen in Freebuff & Co.

MifBlender wirkt nur in einer App, in der dieser MCP-Server eingerichtet ist. Prüfe vor jeder Nutzung, ob die `bl_*`-Werkzeuge wirklich vorhanden sind. Wenn nicht: nicht so tun, als wäre die Verbindung da, sondern die Setup-Schritte nennen und — falls gewollt — den Headless-Weg (bpy-Skripte) aus [Form und Zusammenhalt](Form-und-Zusammenhalt.md) weiterverwenden. Führe `setup` nicht ohne ausdrücklichen Wunsch des Nutzers aus, weil es Client-Konfigurationen ändert.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann blender/MifBlender.md und blender/Form-und-Zusammenhalt.md.
Aufgabe: Prüfe zuerst mit bl_status, ob MifBlender in dieser Sitzung verbunden ist. Wenn ja: Baue in Blender einen <Objekt, z. B. Laternenpfahl> nach der Reihenfolge Form -> Farbe -> Material -> Licht -> Extras -> Kamera und rendere Zwischenstände, die du gegen das Vorbild prüfst. Wenn nein: Sag es klar und nenne die Setup-Schritte, ohne etwas zu installieren.
Grenzen: Kein setup ausführen, keine Tokens ausgeben, nichts ohne Auftrag ändern. Jedes Teil muss auf Kontakt sitzen.
Ergebnis: Was gebaut wurde, Quelle (mifsopo1/MifBlender, Dateipfad, Lizenz), Geprüft (Renders), Offen.
```
