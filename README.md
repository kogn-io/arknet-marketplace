# arknet Open Core — Claude Code Plugin Marketplace

The open-core plugin marketplace of [arknet](https://github.com/kogn-io/arknet), maintained by **kogn.io**.

## English

### What is a Claude Code Plugin Marketplace?

A Plugin Marketplace is a curated registry of [Claude Code Plugins](https://docs.anthropic.com/en/docs/claude-code/plugins). It allows users to discover and install plugins (such as MCP servers) directly from within Claude Code using the `/plugin` command — no manual configuration needed.

For details on how marketplaces work, see the [official Plugin documentation](https://docs.anthropic.com/en/docs/claude-code/plugins).

### Available Plugins

| Plugin | Description |
|--------|-------------|
| [jdt-mcp-server](https://github.com/hauschel-ai-tools/jdt-mcp-server) | MCP Server exposing Eclipse JDT features for Java development — code analysis, refactoring, type hierarchies, find references, and more. |
| [arknet](https://github.com/kogn-io/arknet-plugin) | DDD architecture models that machines understand — requirements, use cases, glossary, bounded contexts and ADRs, validatable (SHACL), queryable (SPARQL), AI-ready (MCP). |

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (v1.0.0+)
- For jdt-mcp-server: Java 21 or newer
- For arknet: a running arknet MCP server (see the [plugin README](https://github.com/kogn-io/arknet-plugin#requirements))

### Installation

All commands below are run **inside Claude Code** (not in a regular terminal).

#### Step 1: Add this marketplace

```
/plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git
```

The marketplace registers under the name `arknet-open-core`.

#### Step 2: Install a plugin

```
/plugin install jdt-mcp-server@arknet-open-core
/plugin install arknet@arknet-open-core
```

Then load it into the running session:

```
/reload-plugins
```

#### Step 3: Verify

Run `/plugin` and check that the plugin is listed as installed. `/mcp` shows the plugin's MCP server as connected (arknet only once its MCP server is running).

### Update

Fetch the latest plugin versions from the marketplace, then update the plugin from the `/plugin` menu:

```
/plugin marketplace update arknet-open-core
/plugin
```

Afterwards run `/reload-plugins`.

### Uninstall

```
/plugin uninstall jdt-mcp-server@arknet-open-core
/plugin uninstall arknet@arknet-open-core
```

### Migrating from `hauschel-plugins`

This marketplace used to live at `hauschel-ai-tools/claude-code-marketplace` and was registered as `hauschel-plugins`. Switch existing installations in this order (the examples use arknet; do the same for jdt-mcp-server if you use it):

**1. Projects with project scope** (shell, in each such project directory):

```
claude plugin uninstall arknet@hauschel-plugins --scope project
claude plugin marketplace remove hauschel-plugins --scope project
claude plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git --scope project
claude plugin install arknet@arknet-open-core --scope project
```

If the remove line reports that `hauschel-plugins` is not declared in project settings, ignore it and continue. Then commit the updated `.claude/settings.json`.

**2. Projects with local scope** (shell, in each such project directory) — uninstall now, reinstall after step 3:

```
claude plugin uninstall arknet@hauschel-plugins --scope local
```

If the project's `.claude/settings.json` also declares `hauschel-plugins`, additionally run `claude plugin marketplace remove hauschel-plugins --scope project` and `claude plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git --scope project` there, then commit the updated `.claude/settings.json`.

**3. Your user settings** (inside Claude Code; skip the uninstall/install lines for plugins you have not installed with user scope):

```
/plugin uninstall arknet@hauschel-plugins
/plugin marketplace remove hauschel-plugins
/plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git
/plugin install arknet@arknet-open-core
```

**4. Reinstall the local-scope projects** from step 2 (shell, in each project directory):

```
claude plugin install arknet@arknet-open-core --scope local
```

Afterwards run `/reload-plugins` in every running Claude Code session (or start a new one).

### License

This marketplace is licensed under the [Apache License 2.0](LICENSE). Individual plugins may have their own licenses — check the respective plugin repositories for details.

---

## Deutsch

### Was ist ein Claude Code Plugin Marketplace?

Ein Plugin Marketplace ist ein kuratiertes Verzeichnis von [Claude Code Plugins](https://docs.anthropic.com/en/docs/claude-code/plugins). Er ermoeglicht es, Plugins (z.B. MCP-Server) direkt in Claude Code mit dem `/plugin`-Befehl zu entdecken und zu installieren — ohne manuelle Konfiguration.

Details zur Funktionsweise findest du in der [offiziellen Plugin-Dokumentation](https://docs.anthropic.com/en/docs/claude-code/plugins).

### Verfuegbare Plugins

| Plugin | Beschreibung |
|--------|-------------|
| [jdt-mcp-server](https://github.com/hauschel-ai-tools/jdt-mcp-server) | MCP-Server fuer Eclipse JDT-Features in der Java-Entwicklung — Code-Analyse, Refactoring, Typ-Hierarchien, Referenzen finden und mehr. |
| [arknet](https://github.com/kogn-io/arknet-plugin) | DDD-Architekturmodelle, die Maschinen verstehen — Requirements, Use Cases, Glossar, Bounded Contexts und ADRs, validierbar (SHACL), abfragbar (SPARQL), AI-ready (MCP). |

### Voraussetzungen

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installiert (v1.0.0+)
- Fuer jdt-mcp-server: Java 21 oder neuer
- Fuer arknet: ein laufender arknet-MCP-Server (siehe [Plugin-README](https://github.com/kogn-io/arknet-plugin#requirements))

### Installation

Alle Befehle werden **in Claude Code** ausgefuehrt (nicht im normalen Terminal).

#### Schritt 1: Diesen Marketplace hinzufuegen

```
/plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git
```

Der Marketplace registriert sich unter dem Namen `arknet-open-core`.

#### Schritt 2: Ein Plugin installieren

```
/plugin install jdt-mcp-server@arknet-open-core
/plugin install arknet@arknet-open-core
```

Danach in die laufende Session laden:

```
/reload-plugins
```

#### Schritt 3: Pruefen

`/plugin` aufrufen und pruefen, dass das Plugin als installiert gelistet ist. `/mcp` zeigt den MCP-Server des Plugins als verbunden (bei arknet erst, wenn dessen MCP-Server laeuft).

### Aktualisieren

Die neuesten Plugin-Versionen aus dem Marketplace holen, dann das Plugin im `/plugin`-Menue aktualisieren:

```
/plugin marketplace update arknet-open-core
/plugin
```

Anschliessend `/reload-plugins` ausfuehren.

### Deinstallieren

```
/plugin uninstall jdt-mcp-server@arknet-open-core
/plugin uninstall arknet@arknet-open-core
```

### Umstieg von `hauschel-plugins`

Dieser Marketplace lag frueher unter `hauschel-ai-tools/claude-code-marketplace` und war als `hauschel-plugins` registriert. Bestehende Installationen in dieser Reihenfolge umstellen (die Beispiele zeigen arknet; fuer jdt-mcp-server genauso, falls genutzt):

**1. Projekte mit Projekt-Scope** (Shell, im jeweiligen Projektordner):

```
claude plugin uninstall arknet@hauschel-plugins --scope project
claude plugin marketplace remove hauschel-plugins --scope project
claude plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git --scope project
claude plugin install arknet@arknet-open-core --scope project
```

Meldet die remove-Zeile, dass `hauschel-plugins` nicht in den Projekt-Einstellungen deklariert ist, ignorieren und weitermachen. Danach die geaenderte `.claude/settings.json` committen.

**2. Projekte mit lokalem Scope** (Shell, im jeweiligen Projektordner) — jetzt deinstallieren, nach Schritt 3 neu installieren:

```
claude plugin uninstall arknet@hauschel-plugins --scope local
```

Deklariert die `.claude/settings.json` des Projekts ebenfalls `hauschel-plugins`, dort zusaetzlich `claude plugin marketplace remove hauschel-plugins --scope project` und `claude plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git --scope project` ausfuehren und die Datei committen.

**3. Deine Benutzer-Einstellungen** (in Claude Code; uninstall-/install-Zeilen fuer Plugins weglassen, die du nicht im Benutzer-Scope installiert hast):

```
/plugin uninstall arknet@hauschel-plugins
/plugin marketplace remove hauschel-plugins
/plugin marketplace add https://github.com/kogn-io/arknet-marketplace.git
/plugin install arknet@arknet-open-core
```

**4. Die Projekte mit lokalem Scope** aus Schritt 2 neu installieren (Shell, im jeweiligen Projektordner):

```
claude plugin install arknet@arknet-open-core --scope local
```

Anschliessend in jeder laufenden Claude-Code-Session `/reload-plugins` ausfuehren (oder eine neue starten).

### Lizenz

Dieser Marketplace steht unter der [Apache License 2.0](LICENSE). Einzelne Plugins koennen eigene Lizenzen haben — siehe die jeweiligen Plugin-Repositories fuer Details.

---

## Maintainer

kogn.io
