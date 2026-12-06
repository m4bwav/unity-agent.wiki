The **.NET SDK** is optional for unity-agent. The offline compile check runs `dotnet build` on the project files Unity generates, and when no system SDK exists it uses the one inside every Unity install (`Editor\Data\DotNetSdk`). Install a system SDK only if you want `dotnet` on your PATH for other work, or the probe reports none.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
dotnet --version
```

If it prints a version number, skip to [Getting started](Getting-Started). If it prints `'dotnet' is not recognized` or `command not found`, install it below.

## Windows

1. Go to Microsoft's page, <https://dotnet.microsoft.com/download>, and click the newest **.NET SDK** for Windows x64.
2. Run the installer, then open a new terminal.

Or with winget:

```sh
winget install --id Microsoft.DotNet.SDK.10 --exact
```

## macOS

Not tested on macOS; written from <https://learn.microsoft.com/dotnet/core/install/macos>, read 2026-12-06. Download the macOS installer from the same download page and open it.

## Linux

Not tested on Linux; written from <https://learn.microsoft.com/dotnet/core/install/linux>, read 2026-12-06. That page lists the package for each distribution; on Ubuntu, `sudo apt install dotnet-sdk-10.0`.

## Check the install

```sh
dotnet --version
```

```text
10.0.401
```

That is from Windows 11 on 2026-12-06.

## If something goes wrong

- `'dotnet' is not recognized` right after installing: open a new terminal, or restart the agent.
- More in [Troubleshooting](Troubleshooting).
