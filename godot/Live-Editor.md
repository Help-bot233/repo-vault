---
typ: thema
titel: Godot-Editor live — Godot AI
repo: hi-godot/godot-ai
repo_url: https://github.com/hi-godot/godot-ai
commit: "8e8408d"
stand: 2026-12-14
lizenz: MIT
godot: "4.7+"
version: 4.6.1
extra: false
lokal: repos/godot-ai
tags: [godot, mcp, ki, addon, editor]
aliases: [Live-Editor, Godot AI, Godot MCP]
---

# Godot-Editor live — Godot AI

Repo: https://github.com/hi-godot/godot-ai · MIT
Add-on-Version 4.6.1 · Voraussetzung: Godot 4.7+ (nicht Brandung 4.3)
Stand: Commit `8e8408d`, 14.12.2026 · Lokal: `repos/godot-ai` · Quellen-Notiz: [godot-ai](../quellen/godot-ai.md)

> [!info] Auf einen Blick
> - **Was:** Verbindet einen MCP-Client mit einem **live laufenden Godot-Editor**. Die KI kann Szenen aufbauen, Knoten und Skripte bearbeiten und prüfen.
> - **Godot:** 4.7 oder neuer — nicht in Brandung (4.3).
> - **Einrichten nur auf Wunsch:** „Configure“ ändert Client-Konfigurationen.

## Was das ist

Godot AI verbindet einen MCP-Client mit einem **live laufenden Godot-Editor**. Die KI kann Szenen aufbauen, Knoten und Skripte bearbeiten und prüfen, Signale verdrahten und UI, Materialien, Animation, Partikel, Kameras und Umgebungen einrichten — 47 Werkzeuge, 205 Operationen. GDScript wird vollständig unterstützt (prüfen, hot-reloaden, anhängen, gliedern). C# ist nur Text: schreiben und gliedern, aber nicht bauen und keine Compiler-Fehler melden; Anhängen braucht einen .NET-Editor-Build.

Ablauf: MCP-Client → `godot-ai attach` (stdio) → Python-Server (HTTP; Neuinstallationen nutzen Port 8642, Upgrades behalten ihren gespeicherten Port) → Editor-Plugin (WebSocket, Port 9500, nur lokal). Beide Verbindungen nutzen getrennte, rotierende Berechtigungen. Ein bloßer `http://127.0.0.1:8642/mcp`-Eintrag kann sich nicht anmelden — immer den vom Dock erzeugten Befehl verwenden.

## Aufbau des Repos

- `plugin/addons/godot_ai/` — Add-on-Quelle (wird als ZIP/Release oder über die AssetLib installiert).
- `docs/TOOLS.md` — Werkzeugliste und Operationen.
- `docs/testing.md`, `docs/plugin-architecture.md`, `docs/client-configuration.md`, `docs/verification.md` — weitere Doku.
- `src/`, `script/`, `tests/` — Python-Server, Skripte, Tests.

## Einrichten (nur auf Wunsch des Nutzers)

Voraussetzung: Godot 4.7+, uv (führt den Python-Server aus), ein MCP-Client.

1. uv installieren (Windows: PowerShell-Befehl von astral.sh).
2. Add-on aus Godots AssetLib oder aus einem GitHub-Release in `dein-projekt/addons/godot_ai/` installieren.
3. Aktivieren: Projekt → Projekteinstellungen → Plugins → Godot AI.
4. Im Godot-AI-Dock „Configure“ beim gewünschten Client oder „Configure all“ drücken. Den Client danach neu starten, falls er es nicht merkt.

Wichtig: Aus dem Projektverzeichnis heraus starten, damit der Client seine Konfiguration an der richtigen Stelle schreibt. „Configure“ entfernt vorhandene `godot-ai`-Einträge aus allen Bereichen, bevor es den gewählten schreibt; das kann eine eingecheckte `.mcp.json` ändern. Bereich per Editor-Einstellung `godot_ai/mcp_client_scope` auf `project` oder `local` stellen.

Aktualisieren: Über die Schaltfläche „Update“ im Dock. Niemals eine neue Version über einen vorhandenen `addons/godot_ai/`-Ordner entpacken.

## Arbeiten damit

- Werkzeugliste und Operationen: `docs/TOOLS.md` im Repo.
- Tests schreiben und laufen lassen: `docs/testing.md`. Eigene Add-ons/Werkzeuge: `docs/plugin-architecture.md` und die Repo-Doku lesen.
- Typische Aufträge: „Zeige die aktuelle Szenenhierarchie“, „Erstelle eine Camera3D namens MainCamera unter /Main“, „Lasse die Szenentests laufen“.

## Sicherheit

- Signierte Releases, der Updater im Editor prüft Signatur und jede Datei vor der Installation.
- Schreibzugriffe bleiben im Projekt. `project.godot`, `override.cfg` und `.godot/` sind tabu.
- Telemetrie ist anonym und ohne Code oder Projektnamen; abschalten mit `GODOT_AI_DISABLE_TELEMETRY=true` bzw. `DISABLE_TELEMETRY=true` oder im Editor.
- Führe „Configure“ oder eine Installation nicht ohne ausdrücklichen Wunsch des Nutzers aus, weil Client-Konfigurationen geändert werden. Melde, was die Schaltfläche ändern wird.

## Grenzen in Freebuff

Godot AI wirkt nur in einer App, in der dieser MCP-Server eingerichtet ist. Prüfe, ob die Godot-AI-Werkzeuge tatsächlich vorhanden und verbunden sind, bevor du so tust, als könntest du in einem offenen Editor arbeiten. Wenn nicht: Setup-Schritte nennen oder direkt an den Projektdateien arbeiten und das mit dem Nutzer abstimmen.

## Prompt

```text
Nutze den Repo-Vault unter D:\Freebuff Vault\Repo-Vault.
Lies zuerst AGENTS.md und INDEX.md, dann godot/Live-Editor.md und docs/TOOLS.md in repos/godot-ai.
Aufgabe: Prüfe zuerst, ob Godot AI in dieser Sitzung mit einem laufenden Godot-Editor verbunden ist und ob mein Projekt Godot 4.7+ nutzt. Wenn ja: <konkrete Aufgabe, z. B. eine MainCamera unter /Main anlegen und die Szenenhierarchie zeigen>. Wenn nein: Sag es klar und beschreibe die Einrichtung, ohne etwas zu installieren oder Projektdateien zu ändern.
Grenzen: Kein Configure und keine Installation ohne Freigabe. project.godot, override.cfg und .godot/ nicht anfassen. Nur belegte Werkzeuge aus docs/TOOLS.md nennen.
Ergebnis: Was passiert ist, Quelle (hi-godot/godot-ai, Dateipfad, MIT-Lizenz), Geprüft, Offen.
```
