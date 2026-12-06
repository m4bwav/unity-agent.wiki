Errors a missing or wrong prerequisite gives, and their fixes.

## Unity CLI

- **`'unity' is not recognized`** (Windows) or **`unity: command not found`**. The CLI is missing, or the terminal started before it was installed. See [Install the Unity CLI](Install-Unity-CLI), then open a new terminal or call `%LOCALAPPDATA%\Unity\bin\unity.exe` by its full path.
- **The probe's `cli` is `null`.** Same cause; the probe looks on the PATH and in the default install folder.
- **`unity status` never reports ready.** The project lacks the Pipeline package, or the editor has not picked it up. After `unity pipeline install`, stop Play mode and click into the editor window once; the editor reloads the package only when it has focus.

## Unity Editor

- **Your project's version is not in `unity editors --installed`.** Install it ([Install the Unity Editor](Install-Unity)).
- **A batchmode run fails with the project lockfile in use.** The editor already has the project open. Close it, or use the live-editor commands instead.

## Unity Hub's own command line

- **`Cannot find module '--headless'`.** Agent and editor terminals set `ELECTRON_RUN_AS_NODE=1`, which makes Unity Hub run as plain Node. Clear it for that command, for example `env -u ELECTRON_RUN_AS_NODE "C:\Program Files\Unity Hub\Unity Hub.exe" -- --headless editors --installed`. Prefer the `unity` CLI when you have it.

## PowerShell

- **`running scripts is disabled on this system`.** Start the script with `-ExecutionPolicy Bypass`: `pwsh -NoProfile -ExecutionPolicy Bypass -File unity_probe.ps1`.
- **`pwsh: command not found`** (macOS, Linux). See [Install PowerShell](Install-PowerShell).

## .NET

- **The compile check finds no SDK.** It falls back to the SDK inside the Unity install; if that folder is missing too, install one ([Install .NET](Install-DotNet)).
