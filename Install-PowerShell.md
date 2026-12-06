You need **PowerShell** to run unity-agent's two scripts, `unity_probe.ps1` and `unity_headless.ps1`. Windows comes with Windows PowerShell 5.1, and the scripts are tested on it and on PowerShell 7, so on Windows there is nothing to install. On macOS and Linux, install PowerShell 7.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
pwsh --version
```

If it prints `PowerShell 7` or later, skip to [Getting started](Getting-Started). On Windows, `powershell` (5.1) is always there and works too.

## Windows

Optional. To add PowerShell 7 next to the built-in one:

```sh
winget install --id Microsoft.PowerShell --exact
```

Open a new terminal afterwards.

## macOS

Not tested on macOS; written from <https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-macos>, read 2026-12-06. With Homebrew: `brew install --cask powershell`.

## Linux

Not tested on Linux; written from <https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-linux>, read 2026-12-06. That page has the steps for each distribution; on Ubuntu, Microsoft's package repository, then `sudo apt install powershell`.

## Check the install

```sh
pwsh --version
```

```text
PowerShell 7.7.0
```

That is from Windows 11 on 2026-12-06.

## If something goes wrong

- `running scripts is disabled on this system` (Windows): run the script with `pwsh -NoProfile -ExecutionPolicy Bypass -File <script>`, which changes nothing for the rest of the system.
- More in [Troubleshooting](Troubleshooting).
