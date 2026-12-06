New to this? Do these in order, skipping any you already have.

1. The Unity CLI ([Install the Unity CLI](Install-Unity-CLI)). Skip if `unity --version` prints a version.
2. A Unity Editor for your project ([Install the Unity Editor](Install-Unity)). Skip if `unity editors --installed` lists the version your project uses.
3. PowerShell. Windows already has it. On macOS or Linux, install PowerShell 7 ([Install PowerShell](Install-PowerShell)) to run the two bundled scripts.
4. Optional: the .NET SDK ([Install .NET](Install-DotNet)). The offline compile check uses the SDK inside the Unity install when there is no system one, so most people can skip this.
5. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

From the README (not run for this wiki):

<!-- snippets: skip (install commands change the agent setup) -->
```sh
/plugin marketplace add m4bwav/unity-agent
/plugin install unity-agent@unity-agent
```

Agents that read Agent Skills can instead link each folder under `skills/` into their skills folder; the [README](https://github.com/m4bwav/unity-agent#install) has the commands for Windows, macOS and Linux.

## First run

Open a terminal in your Unity project's folder and ask your agent something like "which Unity editors are installed, and is the editor open?". The agent runs the probe script and answers from its JSON. You can run it yourself:

```sh
pwsh -NoProfile -File <plugin folder>/skills/unity-agent-cli/scripts/unity_probe.ps1
```

It prints one JSON object: the CLI path and version, installed editors, running editors, the Pipeline package state, the project lockfile and the .NET SDKs it can reach. On the PC that checked this page (Windows 11, 2026-12-06) it began:

```text
{
  "probedAt": "2026-12-06T12:48:51",
  "cli": {
    "path": "C:\\Users\\<you>\\AppData\\Local\\Unity\\bin\\unity.exe",
    "version": "1.0.1"
  },
```

On Windows without PowerShell 7, use `powershell` in place of `pwsh`.
