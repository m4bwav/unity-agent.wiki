unity-agent is a set of five agent skills that teach an AI coding agent to drive Unity: through Unity's official `unity` command-line tool, headlessly in batchmode, or over MCP, and to prove each step from logs and JSON instead of trusting its own reply. The full description is in the [README](https://github.com/m4bwav/unity-agent#readme).

New to this? Start with [Getting started](Getting-Started).

## Setup

- [Getting started](Getting-Started): what to install, in order, and the first run.
- [Install the Unity CLI](Install-Unity-CLI), the `unity` program most of the skills call.
- [Install the Unity Editor](Install-Unity), the editor your project opens in.
- [Install PowerShell](Install-PowerShell), for the two bundled scripts on macOS and Linux.
- [Install .NET](Install-DotNet), optional, for the offline compile check.
- [Troubleshooting](Troubleshooting).

## The skills

| Skill | Job |
|---|---|
| `unity-agent-cli` | The official Unity CLI and Pipeline package: editors, open and close, live Editor commands, tests, builds, `unity mcp` |
| `unity-agent-headless` | Batchmode, the Test Framework from the command line, an offline compile check, log locations |
| `unity-agent-mcp` | Which MCP bridge fits which client, and when MCP beats the CLI |
| `unity-agent-workflow` | Working safely in a Unity repo: the verification ladder, YAML and .meta rules, tests; building scenes from a description, changing prefabs, taking pictures and finding broken or hidden objects ([scenes.md](https://github.com/m4bwav/unity-agent/blob/master/skills/unity-agent-workflow/references/scenes.md)) |
| `unity-agent-packages` | Unity packages from scripts: manifest edits, OpenUPM, version traps |
