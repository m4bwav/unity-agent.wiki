You need **the Unity CLI**, the `unity` program Unity released in 2026, for most of what unity-agent does: listing and installing editors, opening a project, running tests and builds, and sending commands to a running editor. It is free and installs per user, with no admin rights.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
unity --version
```

If it prints a version number, skip to [Getting started](Getting-Started). If it prints `'unity' is not recognized` or `command not found`, install it below.

## Windows

With winget, which Windows 10 and 11 ship with:

```sh
winget install --id Unity.CLI --exact
```

It installs to `%LOCALAPPDATA%\Unity\bin` and adds that folder to your user PATH. Close the terminal and open a new one so it sees the new PATH. Until then, call it by its full path:

```powershell
& "$env:LOCALAPPDATA\Unity\bin\unity.exe" --version
```

Unity also publishes an install script at <https://unity.com/install.ps1>. If you use it, download it, read it, then run the saved file. Unity Hub 3.21 and later installs the CLI the first time it starts.

## macOS and Linux

Not tested; written from Unity's CLI documentation, <https://docs.unity.com/en-us/unity-cli>, read 2026-12-06. Unity publishes an install script for each; follow the steps on that page, then open a new terminal.

## Check the install

```sh
unity --version
unity editors --installed
```

On Windows 11 on 2026-12-06 the first printed `1.0.1`, and the second listed each installed editor with its folder:

```text
version	alias	architecture	location	default	upgradeTo	modules
6000.6.8f1	6.6.8f1	x86_64	C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe	false
```

`unity doctor` checks sign-in, the PATH and the editors in one go. `unity self-update` updates the CLI.

## If something goes wrong

- `'unity' is not recognized` right after installing: open a new terminal, or restart the agent, or use the full path above.
- More in [Troubleshooting](Troubleshooting).
