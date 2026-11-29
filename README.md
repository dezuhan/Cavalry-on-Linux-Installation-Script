<img width="1920" height="1080" alt="624708258-57c90df2-c933-49cf-9f70-70b88a37416d" src="https://gist.github.com/user-attachments/assets/acf47363-6bad-4e74-8e38-d0fd49af7c33" />


# Cavalry on Linux Summary from Several Resources (via Wine) — Based on my Elementary OS Distribution

*Tested on Wine 11 with Elementary OS 8.1. Adapted from community guide, including fixes for the Canva-based sign-in issue.*

## Quick install (script)

`install-cavalry.sh` automates steps 0–5 and offers step 7. Run it from a terminal in your desktop session, **without `sudo`**. Choose one way to get and run it.

### Option A: download with curl and run

Copy and paste this into your terminal:

```bash
curl -fL -o install-cavalry.sh https://gist.githubusercontent.com/dezuhan/a6e50a2c3e0432d270d28b0521236efb/raw/install-cavalry.sh \
  && chmod +x install-cavalry.sh \
  && ./install-cavalry.sh
```

This saves the script in your current folder (replacing any file with the same name), makes it executable, and runs it. It only runs if the download succeeds. If `curl` is missing, install it first (for example, `sudo apt install curl`).

> Don't use `curl ... | bash`. The script asks questions, and piping it into `bash` takes over the keyboard input it needs.

### Option B: run a script you already downloaded

Open a terminal in the folder that contains `install-cavalry.sh`, then run:

```bash
chmod +x install-cavalry.sh
./install-cavalry.sh
```

### What the script does

It checks your system and Wine (offering to install or upgrade it), sets up the prefix, then asks where to get the installer:

| Option | What happens |
| --- | --- |
| **1) Local file** (default) | Uses `~/Downloads/Cavalry.msi`. Press Enter to accept it, or type or drag in another `.msi` / `.exe` path. |
| **2) Download online** | Downloads <https://cavalry.studio/downloads/latest/Cavalry.msi> to `~/Downloads/Cavalry.msi`, checks that it is an MSI file, then installs it. If a valid file is already there, you are asked before it is replaced. |

To skip the menu, pass the path directly:

```bash
./install-cavalry.sh /path/to/Cavalry.msi
```

If Cavalry is already in the prefix, the script asks whether to run the installer again (default: no).

The sections below are the manual method.

## 0. Dependencies

Winetricks needs a dialog tool to show its GUI. Install one before running it:

```bash
sudo apt install zenity      # for GNOME (or if unsure)
# or
sudo apt install kdialog     # for KDE Plasma
```

Without one of these, winetricks fails with:

```
No arguments given, so tried to start GUI, but neither zenity
nor kdialog were found.
```

Alternatively, skip the GUI entirely and pass verbs directly, e.g.:

```bash
WINEPREFIX=~/.cavalry winetricks dxvk corefonts
```

## 1. Set up a new Wine prefix

```bash
mkdir -p ~/.cavalry
WINEPREFIX=~/.cavalry winetricks
```

> Note: this creates a 64-bit prefix (Wine's WOW64 mode), which is still experimental in Wine 11. It should work fine for Cavalry, but keep it in mind if you hit unexplained DLL or crash issues later.

## 2. Install fonts and graphics improvements

In Winetricks:

- **Install a Windows DLL or component** → check `dxvk` → OK
- **Install a font** → check `corefonts` → run through all font installs
- **Change settings** → select `fontsmooth=rgb`

These make Cavalry run noticeably smoother.

## 3. Override DLLs

```bash
WINEPREFIX=~/.cavalry winecfg
```

Go to the **Libraries** tab. Under "New override for library," add both:

- `icuuc`
- `icuin`

Set both to **(Native, Builtin)**.

## 4. Install Cavalry

Choose one way to get the installer.

**Option A: local file (default).** Put the installer at `~/Downloads/Cavalry.msi`, or change the path in the command below.

```bash
WINEPREFIX=~/.cavalry wine msiexec /i ~/Downloads/Cavalry.msi
```

**Option B: download online,** then install.

```bash
mkdir -p ~/Downloads
curl -fL -o ~/Downloads/Cavalry.msi https://cavalry.studio/downloads/latest/Cavalry.msi \
  && WINEPREFIX=~/.cavalry wine msiexec /i ~/Downloads/Cavalry.msi
```

`curl -o` overwrites an existing `~/Downloads/Cavalry.msi`.

## 5. Fix the Canva-based sign-in

The most common problem: after logging in via browser, Cavalry opens a **new window** instead of completing sign-in on the original one. This happens because the protocol handler runs from the wrong working directory, breaking IPC between Wine instances.

Find the auto-generated `.desktop` file, usually at:

```
~/.local/share/applications/wine/Programs/Cavalry.desktop
```

**Move** it to:

```
~/.local/share/applications/Cavalry.desktop
```

Edit its contents, replacing [USERNAME] (use absolute paths, not `~` or `$USER`):

```ini
[Desktop Entry]
Name=Cavalry Protocol Handler
Exec=env WINEPREFIX="/home/[USERNAME]/.cavalry" wine "C:\\Program Files\\Cavalry\\Cavalry.exe" %u
Path=/home/[USERNAME]/.cavalry/drive_c/Program Files/Cavalry/
Type=Application
Terminal=false
NoDisplay=true
MimeType=x-scheme-handler/cavalry;text/html;
```

The `Path=` line is the key fix — it lets the second Wine instance's IPC find the original process instead of spawning fresh.

Register the handler:

```bash
update-desktop-database ~/.local/share/applications
xdg-settings set default-url-scheme-handler cavalry Cavalry.desktop
```

If `xdg-settings` errors with "application cannot be found," try the full path to the `.desktop` file instead.

Before testing again, kill any lingering Wine processes so cached state doesn't interfere:

```bash
WINEPREFIX=~/.cavalry wineserver -k
```

If Cavalry doesn't show in your application menu, install the Pins app from Flatpak and disable the **Invisible** toggle. (The script sets `NoDisplay=false`, so this should not be needed if you used it.)

| Install Pins app | Disable Invisible Toggle |
| --- | --- |
| <img width="100%" height="auto" alt="624710203-eae5e3e3-1029-4cb1-bab0-ee5756a37b08" src="https://gist.github.com/user-attachments/assets/53eadafc-b398-40de-9112-8f3416efcd82" /> | <img width="100%" height="auto" alt="624710299-e60811cc-e27a-44c9-b7bd-7f72fd38b0cb" src="https://gist.github.com/user-attachments/assets/8fb37e5a-92c7-4564-a90b-7ffbf74c3940" /> |

Then update again or sign out of your session:

```bash
update-desktop-database ~/.local/share/applications
```

## 6. Run Cavalry

Launch it from your system menu. Sign-in should now complete on the original window, and GPU acceleration should work via dxvk.

## 7. Fix attribute connection drag-and-drop

Once logged in, you'll likely hit a known Wine bug: dragging a connection line ("noodle") between two attributes/layers doesn't appear or doesn't connect. This is separate from the sign-in issue and has its own fix, maintained in [Dhruvin743/cavalry-connection-fix](https://github.com/Dhruvin743/cavalry-connection-fix).

**With the script:** run `./install-cavalry.sh` again after sign-in works. When asked whether to run the Cavalry installer again, answer **no**, then answer **yes** to the drag-and-drop fix.

**What it does:** builds a patched copy of Wine (based on 11.13) with the connection bug fixed, then points your existing Cavalry launcher at that patched `wine` binary instead of the system one. Your `WINEPREFIX` (`~/.cavalry`) and everything already set up stays untouched — only the `wine` executable itself is swapped.

**Requirements:**

- 64-bit Linux
- Cavalry already installed and signing in (steps 1–6 above)
- ~20–60 minutes for the build (needs `git` + compiler tools, which the installer handles)
- Keep Wine on X11/XWayland (default) — avoid Wine's native Wayland driver, which fails to show windows on some NVIDIA setups. Your desktop session itself can still be Wayland.

**Manual steps:**

```bash
git clone https://github.com/Dhruvin743/cavalry-connection-fix.git
cd cavalry-connection-fix
chmod +x install.sh
./install.sh
```

The script will:

1. Ask for confirmation
2. Install `git` and build tools
3. Download Wine 11.13 source, apply the patch, and build it into `~/cavalry-wine`
4. Find your Cavalry `.desktop` launcher and offer to point it at the patched Wine (keeps a `.bak` backup)

After it finishes:

```bash
WINEPREFIX=~/.cavalry wineserver -k
```

Then relaunch Cavalry normally.

**Manually pointing the launcher (if you skip the automatic step):** only the `wine` command changes — `WINEPREFIX` stays the same.

```
before:  Exec=env WINEPREFIX="/home/[USERNAME]/.cavalry" wine "C:\\Program Files\\Cavalry\\Cavalry.exe" %u
after:   Exec=env WINEPREFIX="/home/[USERNAME]/.cavalry" /home/[USERNAME]/cavalry-wine/bin/wine "C:\\Program Files\\Cavalry\\Cavalry.exe" %u
```

**Test it:** try dragging a connection (e.g. Scale X → Scale Y). A pale curved line should follow your cursor and the connection should take when you release. Note: the line is a simple stand-in, not Cavalry's exact styled noodle — cosmetic only.

**Troubleshooting:**

| Symptom | Fix |
| --- | --- |
| `Permission denied` running the script | `chmod +x install.sh`, then retry |
| Build fails on a missing package | Check `docs/TECHNICAL.md` in the repo |
| Patch fails to apply | You're likely on a different base Wine version than 11.13; see `docs/TECHNICAL.md` |
| Cavalry runs but drag still doesn't work | Confirm the launcher points at `~/cavalry-wine/bin/wine`, and run `wineserver -k` before relaunching |
| Windows missing after enabling Wine's native Wayland driver | Switch back to the default X11/XWayland |

## Known issues

- **Immutable distros** (Bluefin, Silverblue, etc.): Bottles and containerized Wine setups have been reported unreliable for this specific sign-in flow. Overlaying Wine directly (e.g. `rpm-ostree install wine winetricks`) has worked better for some users.

## References

- [micahlt/CavalryOnLinux gist](https://gist.github.com/micahlt/3c97f834adaf688fe18344c0f546466c) — original Wine prefix setup, DLL overrides, and initial `.desktop` protocol handler steps (sections 1–4).
- Comments on the gist above:
  - [@erich-muller](https://gist.github.com/micahlt/3c97f834adaf688fe18344c0f546466c?permalink_comment_id=6115336#gistcomment-6115336) — root cause and fix for the sign-in "opens a new window" bug via the `Path=` line in the `.desktop` file (section 5).
  - [@azacio](https://gist.github.com/micahlt/3c97f834adaf688fe18344c0f546466c?permalink_comment_id=6115786#gistcomment-6115786) — confirmed fix combining the mimetype edit, `Path=` line, and moving the `.desktop` file out of the `wine/Programs` subfolder; also confirmed overlaying Wine works on immutable distros like Bluefin (section 5, Known issues).
  - [@kabaww](https://gist.github.com/micahlt/3c97f834adaf688fe18344c0f546466c?permalink_comment_id=6107987#gistcomment-6107987) — wrapper launcher script pattern for absolute-path `WINEPREFIX` handling.
- [Dhruvin743/cavalry-connection-fix](https://github.com/Dhruvin743/cavalry-connection-fix) — patched Wine build (based on Wine 11.13) fixing attribute connection drag-and-drop, plus its `install.sh` automation (section 7).
