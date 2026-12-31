# Plugin Development

AeroAgent supports a plugin system that extends its tool capabilities with custom scripts. Plugins are installed locally and run as subprocesses with a cleared environment.

## Plugin Structure

Each plugin lives in its own folder, named after the plugin id, inside the plugins directory:

| Installation | Plugins directory |
| --- | --- |
| Linux | `~/.config/aeroftp/plugins/`, or `$XDG_CONFIG_HOME/aeroftp/plugins/` when that variable is set |
| macOS | `~/Library/Application Support/aeroftp/plugins/` |
| Windows | `%APPDATA%\aeroftp\plugins\` |
| Windows portable | `data\aeroftp\plugins\` beside the executable |

A plugin folder has the following structure:

```
my_plugin/             # Same name as the manifest id
  plugin.json          # Manifest (required)
  my-tool-script.sh    # Tool script(s)
  hook-script.sh       # Hook script(s) (optional)
```

## Manifest Format

The `plugin.json` manifest defines the plugin metadata, tools, and hooks:

```json
{
  "id": "my_plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "author": "Your Name",
  "enabled": true,
  "tools": [
    {
      "name": "my_tool",
      "description": "What this tool does",
      "parameters": [
        {
          "name": "input",
          "type": "string",
          "description": "The input to process",
          "required": true
        },
        {
          "name": "verbose",
          "type": "boolean",
          "description": "Enable verbose output",
          "required": false
        }
      ],
      "dangerLevel": "medium",
      "command": "./my-tool-script.sh"
    }
  ],
  "hooks": [
    {
      "event": "transfer:complete",
      "command": "hook-script.sh",
      "filter": "*.csv"
    }
  ]
}
```

### Manifest Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier (alphanumeric + underscore only) |
| `name` | string | Yes | Human-readable name |
| `version` | string | Yes | Semver version |
| `author` | string | Yes | Author name |
| `enabled` | boolean | No | Whether the plugin is active (default: `true`) |
| `tools` | array | Yes | List of tool definitions |
| `hooks` | array | No | List of event hooks |

## Tool Definition

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Tool name (used in AI function calling) |
| `description` | string | Yes | What the tool does (shown to the AI model) |
| `parameters` | array | Yes | Input parameters |
| `dangerLevel` | string | No | `"safe"`, `"medium"`, or `"high"` (default: `"medium"`) |
| `command` | string | Yes | Executable script, relative to the plugin directory, written as `./script.sh`. A bare name is looked up in `PATH`. Absolute paths, `..` and shell metacharacters are refused |
| `integrity` | string | No | SHA-256 hash of the script, 64 **lowercase** hex characters (the comparison is case-sensitive), checked before each run when present |

### Parameter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Parameter name |
| `type` | string | Yes | `"string"`, `"boolean"`, `"number"` |
| `description` | string | Yes | What the parameter does |
| `required` | boolean | No | Whether the parameter is required (default: `false`) |

### Danger Levels

| Level | Behavior | Use Case |
|-------|----------|----------|
| `safe` | **Elevated to `medium`** - plugins cannot bypass the approval gate | Read-only operations |
| `medium` | Requires user approval before execution | File modifications, API calls |
| `high` | Requires user approval, shown with warning | Destructive operations |

::: warning Minimum Danger Level
Plugin tools declared as `"safe"` are automatically elevated to `"medium"` at load time. This prevents plugin authors from bypassing the tool approval gate. Only built-in AeroAgent tools can be marked as `"safe"`.
:::

## Tool Execution Protocol

Tools communicate via **stdin/stdout**:

1. AeroAgent passes parameters as a JSON object on **stdin**
2. The script processes the input
3. The script writes its result to **stdout**
4. Exit code `0` indicates success; non-zero indicates failure
5. **stderr** output is captured as the error message on failure

### Example Tool Script

```bash
#!/bin/bash
# my-tool-script.sh - Reads JSON from stdin, processes it, writes result to stdout

# Read the full stdin JSON
INPUT=$(cat)

# Extract parameters using jq
FILE=$(echo "$INPUT" | jq -r '.input // empty')
VERBOSE=$(echo "$INPUT" | jq -r '.verbose // false')

if [ -z "$FILE" ]; then
  echo "Error: 'input' parameter is required" >&2
  exit 1
fi

# Do the work
RESULT=$(wc -l < "$FILE" 2>/dev/null)
if [ $? -ne 0 ]; then
  echo "Error: Could not read file '$FILE'" >&2
  exit 1
fi

# Output result as JSON
echo "{\"line_count\": $RESULT, \"file\": \"$FILE\"}"
```

### Execution Environment

Plugin scripts run with your user's permissions, under these limits:

- Environment variables are stripped - only minimal safe variables are restored (`PATH`, `HOME`, `LANG`, `LC_ALL`, `TERM`, `TMPDIR`)
- The working directory is the plugin directory
- A script is stopped 30 seconds after AeroFTP has finished writing the arguments to its stdin. Always read stdin to the end: a script that does not can block AeroFTP before that limit starts, when the arguments are larger than the pipe buffer
- More than 1 MB on stdout is refused. The size is checked when the script ends, and stderr has no limit

## Hook Events

The manifest accepts hooks, but AeroFTP 4.3.1 does not run them. This section describes the manifest format only.

### Available Events

| Event | Trigger | Context Data |
|-------|---------|-------------|
| `file:created` | A new file is created locally | `{ "path": "/path/to/file" }` |
| `file:deleted` | A file is deleted locally | `{ "path": "/path/to/file" }` |
| `transfer:complete` | A file transfer finishes | `{ "path": "/path/to/file", "direction": "upload\|download" }` |
| `sync:complete` | A sync operation finishes | `{ "profile": "...", "stats": {...} }` |

### Hook Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `event` | string | Yes | Event name to listen for |
| `command` | string | Yes | Script to execute |
| `filter` | string | No | Glob pattern to filter (e.g., `"*.csv"`) |
| `integrity` | string | No | SHA-256 hash of the script |

### Example Hook Script

```bash
#!/bin/bash
# On transfer complete, log the file to a CSV

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.path')
DIRECTION=$(echo "$INPUT" | jq -r '.direction')
TIMESTAMP=$(date -Iseconds)

echo "$TIMESTAMP,$DIRECTION,$FILE_PATH" >> "$HOME/.config/aeroftp/transfer-log.csv"
```

## SHA-256 Integrity Verification

When a tool in `plugin.json` has an `integrity` hash, AeroFTP recomputes the SHA-256 of the file with that name in the plugin directory before every execution and compares them. This protects the command only when it is written as `./script.sh`: a bare name runs the program found in `PATH`, which is not the file that was checked. AeroFTP does not write the hash for you:

- If the hash matches, the script executes normally
- If the hash does not match, execution is blocked and an error is reported
- If the manifest has no hash, the script executes without this check

## GitHub Plugin Registry

The remote registry is disabled in AeroFTP 4.3.1 until the app can verify a signed registry: browsing and installing from it return an error. To install a plugin, create its folder with a `plugin.json` in the [plugins directory](#plugin-structure) of your installation. The folder name must be the same as the manifest `id`: with a different name the plugin is listed, but its tools fail with `Plugin '<id>' not found`. See [Supply chain](/security/supply-chain#plugin-registry).

## Managing Plugins

The **Plugins** tab in the AeroAgent settings lists the installed plugins with their tools and a remove button. To disable a plugin, set `"enabled": false` in its `plugin.json`.

## Example: Complete Plugin

Here is a complete plugin that provides a word count tool and declares a transfer hook (not run by AeroFTP 4.3.1):

### `plugin.json`

```json
{
  "id": "file_stats",
  "name": "File Stats",
  "version": "1.0.0",
  "author": "AeroFTP Community",
  "enabled": true,
  "tools": [
    {
      "name": "word_count",
      "description": "Count words, lines, and characters in a file",
      "parameters": [
        {
          "name": "path",
          "type": "string",
          "description": "Path to the file to analyze",
          "required": true
        }
      ],
      "dangerLevel": "medium",
      "command": "./word-count.sh"
    }
  ],
  "hooks": [
    {
      "event": "transfer:complete",
      "command": "log-transfer.sh",
      "filter": "*.txt"
    }
  ]
}
```

### `word-count.sh`

```bash
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.path')

if [ ! -f "$FILE" ]; then
  echo "File not found: $FILE" >&2
  exit 1
fi

WORDS=$(wc -w < "$FILE")
LINES=$(wc -l < "$FILE")
CHARS=$(wc -c < "$FILE")

echo "{\"words\": $WORDS, \"lines\": $LINES, \"characters\": $CHARS, \"file\": \"$FILE\"}"
```

AeroFTP runs the script directly, so on Linux and macOS it must be executable. From the plugin folder:

```bash
chmod +x word-count.sh
```

### `log-transfer.sh`

```bash
#!/bin/bash
INPUT=$(cat)
echo "$(date -Iseconds) | $(echo "$INPUT" | jq -c '.')" >> "$HOME/.config/aeroftp/transfer-log.jsonl"
```

## Best Practices

- Keep tool scripts small and focused on a single task
- Always validate input parameters and exit with a non-zero code on errors
- Write error messages to **stderr**, results to **stdout**
- Use JSON for structured output so AeroAgent can parse the result
- Set appropriate danger levels (most tools should be `"medium"`)
- Test scripts independently before packaging as a plugin
- Include a meaningful `description` - this is what the AI model sees when deciding which tool to use
