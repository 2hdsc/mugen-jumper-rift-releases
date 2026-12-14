# Mugen Jumper Rift

Fighting game built on the Ikemen GO engine. This repository only publishes the launcher in the [Releases](https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest); the launcher installs the game and the characters.

## Linux

1. Download and install:

   ```bash
   mkdir -p ~/.local/bin
   curl -L -o ~/.local/bin/mugen-jumper-rift https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-linux-amd64
   chmod +x ~/.local/bin/mugen-jumper-rift
   ~/.local/bin/mugen-jumper-rift install --all
   ```

2. Play from the **Mugen Jumper Rift** shortcut, on the desktop or in the applications menu.

3. If the shortcut doesn't appear, open it from the terminal:

   ```bash
   ~/.local/bin/mugen-jumper-rift
   ```

## Mac (Apple Silicon: M1, M2, M3, M4)

1. Download and install:

   ```bash
   mkdir -p ~/.local/bin
   curl -L -o ~/.local/bin/mugen-jumper-rift https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-darwin-arm64
   chmod +x ~/.local/bin/mugen-jumper-rift
   ~/.local/bin/mugen-jumper-rift install --all
   ```

2. Play from the **Mugen Jumper Rift** app, in Launchpad, in Applications, or via the Desktop shortcut.

3. If the app doesn't appear, open it from the terminal:

   ```bash
   ~/.local/bin/mugen-jumper-rift
   ```

If macOS blocks it, go to System Settings → Privacy & Security → "Open Anyway". Intel Macs are not supported.

## Windows

1. Download the `mugen-jumper-rift-windows-amd64.exe` file from the [latest Release](https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest) and double-click it.

2. The first time, it asks whether it can install the game in `%LOCALAPPDATA%\mugen-jumper-rift` and downloads everything. After that, it opens the game.

3. To play again, double-click the same `.exe`. On Windows there is no desktop shortcut yet: the `.exe` itself opens the game.

If Windows blocks the file (SmartScreen), click "More info" → "Run anyway".

## Update

```bash
~/.local/bin/mugen-jumper-rift self-update
~/.local/bin/mugen-jumper-rift update --all
```

On Windows, use the same `.exe` in place of `~/.local/bin/mugen-jumper-rift`, in PowerShell, from inside the folder where it is.

## Uninstall

On Linux, right-click the menu shortcut and choose **Uninstall Mugen Jumper Rift**. On Linux and Mac you can also do it from the terminal (deletes the game and the shortcuts):

```bash
~/.local/bin/mugen-jumper-rift uninstall
```

On Windows, open PowerShell in the `.exe` folder and run `.\mugen-jumper-rift-windows-amd64.exe uninstall`. It deletes the game folder at `%LOCALAPPDATA%\mugen-jumper-rift` (it asks first and keeps `save/`, unless you use `--purge`).

---

Coming from Mugen Hogwarts? Launchers v0.4.x already moved the old installation to `~/mugen-jumper-rift`. If yours is older than v0.4.0, it can no longer update itself: download the new launcher above and run `install` (to keep your settings and replays, copy the old `save/` folder into the new one).
