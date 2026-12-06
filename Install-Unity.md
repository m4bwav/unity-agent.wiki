You need **a Unity Editor** of the version your project uses. The skills drive that editor; they never install one without asking. Projects record their version in `ProjectSettings/ProjectVersion.txt` (the `m_EditorVersion` line).

## Do you already have it?

With the Unity CLI installed ([Install the Unity CLI](Install-Unity-CLI)), run:

```sh
unity editors --installed
```

If your project's version is in the list, skip to [Getting started](Getting-Started). Editors also live in their own folders; on Windows look under `C:\Program Files\Unity\Hub\Editor\`.

## Windows

The editors on the PC that checked this page were installed earlier; these steps were not rerun for it. Written from <https://docs.unity.com/en-us/unity-cli>, read 2026-12-06.

1. Sign in once, as the CLI asks the first time (a free Unity account and a Personal licence are enough).
2. Install the editor your project uses, for example:

   ```sh
   unity install 6000.6.8f1
   ```

   Add build targets with `-m`, for example `-m android`. `unity releases` lists the versions you can install.
3. Wait for it to finish (several gigabytes).

Unity Hub does the same with buttons: install it from <https://unity.com/download> or with `winget install --id Unity.UnityHub --exact`, sign in, and pick a version on the **Installs** tab. Older versions are on Unity's download archive, <https://unity.com/releases/editor/archive>.

## macOS and Linux

Not tested. The same `unity install` command and Unity Hub exist for both (<https://unity.com/download>, read 2026-12-06).

## Check the install

```sh
unity editors --installed
```

The new version should be in the list, with the folder it went to.

## If something goes wrong

- The editor offers to upgrade your project: cancel unless you mean to, and install the version in `ProjectVersion.txt` instead.
- More in [Troubleshooting](Troubleshooting).
