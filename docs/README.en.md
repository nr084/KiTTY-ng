# KiTTY-ng user guide

[Project website](https://nr084.github.io/KiTTY-ng/en/) · [Русский](README.md) · [Download](https://github.com/nr084/KiTTY-ng/releases/latest)

1. [Installation and first connection](#install)
2. [Sessions and tabs](#sessions)
3. [SSH, keys, and proxies](#ssh)
4. [File transfers](#transfer)
5. [Quick commands and automation](#commands)
6. [Language, themes, and tools](#interface)
7. [Portable profiles](#portable)
8. [Total Commander plugin](#plugin)

<a name="install"></a>

## Installation and first connection

- **Windows.** Download the x64, x86, or ARM64 ZIP, extract it, and run the matching `kitty-ng-<architecture>.exe`.
- **macOS 13+.** Download the Universal DMG for Intel and Apple Silicon, copy the app to a writable folder, and eject the image. If macOS blocks launch, use **System Settings → Privacy & Security → Open Anyway** for the verified package.
- **Linux x86_64.** Make the AppImage executable with `chmod +x ./kitty-ng-*.AppImage`. If FUSE is unavailable, use the AppDir archive or the AppImage flag `--appimage-extract-and-run`.

Select SSH, enter a hostname or IP address and the port (usually 22), then open the connection. Save the session under a name to use it again.

<a name="sessions"></a>

## Sessions and tabs

The Session page lets you create, load, update, and delete profiles. Group them into folders, find them with quick search, and add notes. **Duplicate Session** opens a separate connection. Drag tabs to reorder them. **Restart Session** reconnects the current session.

![KiTTY-ng tabs on Windows](screenshots/windows-tabs-en.png)

<a name="ssh"></a>

## SSH, keys, and proxies

Sign in with a password, SSH key, or agent. Set your private key in the SSH authentication settings. On a first connection or when a server key changes, verify the fingerprint with the administrator. Configure a proxy or use SSH tunnels for local, remote, or dynamic port forwarding.

<a name="transfer"></a>

## File transfers

Use the upload and download commands in the terminal menu. To send files, select them in your file manager and press **Ctrl+C**, then switch to the active SSH terminal and press **Ctrl+V**. On macOS, use **⌘C** in Finder and **⌘V** in the terminal. On Linux, the file manager needs to provide a URI list. On Windows, you can launch an installed copy of WinSCP for a separate file manager window.

![File transfer settings](screenshots/transfer-en.png)

<a name="commands"></a>

## Quick commands and automation

Open **Window → Quick commands** and give each command a name and text. Enable Enter to run it immediately. With Enter disabled, review or edit the command before submitting it. Choose commands from the terminal submenu. Up to 20 entries are shared across the application and stored separately from profiles. Configure session-specific startup commands and scripts in the automation settings.

![Quick command editor](screenshots/quick-commands-en.png)

<a name="interface"></a>

## Language, themes, and tools

The interface is available in English and Russian. On Windows, use **Window → Appearance** to select the system, light, or dark theme. KiTTYgen generates and converts SSH keys, Kageant holds keys for authentication, Klink opens command-line connections, and Kscp and Ksftp handle command-line transfers.

<a name="portable"></a>

## Portable profiles

Back up your settings before migrating. Keep `kitty.ini`, `Sessions`, `SshHostKeys`, and the keys you use in your chosen portable folder. Windows ZIPs include the `kitty-ng.portable` marker. On macOS, keep data alongside the `.app` or select a shared folder in the profile settings. References to keys, certificates, and certain profile files can be stored relative to the portable folder.

<a name="plugin"></a>

## Total Commander plugin

KiTTY-ng FS ships as a separate ZIP for x86 and x64. Open the installer archive in Total Commander, then select your portable profile folder in the plugin settings in Network Neighborhood. You can also set the starting directory and default permissions for newly uploaded files. [Plugin documentation](../kitty-ng-fs/README.en.md).

## Builds and history

[Local builds](build.en.md) · [Compatibility and migration in Russian](migration.md) · [Release notes](releases/)
