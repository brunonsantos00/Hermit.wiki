# Hermit (English)

**Backup and migration for Windows and Linux computers.** · [[Português|Home]]

Hermit makes a full backup of a computer to an external drive and restores everything on another computer: files, program settings, browser data, Wi-Fi networks with passwords, and automatic reinstallation of programs. Nothing to install: it only uses tools that come with the system.

| System | Versions |
|---|---|
| Windows | 10 and 11 |
| Linux | Ubuntu, Debian and Fedora |

## Download

From the [Releases](https://github.com/brunonsantos00/Hermit/releases/latest) page:

| File | Use it for |
|---|---|
| **`Hermit-v2.1.zip`** | Windows and Linux. **Recommended**: extract it to the external drive and use the same folder on both computers |
| **`Hermit-v2.1.exe`** | Windows only, single file. Double-click it and the panel opens (files are extracted to `%LOCALAPPDATA%\Hermit`) |

The executables are not digitally signed. If Windows shows "Windows protected your PC", click **More info → Run anyway**.

## Usage

**Windows:** open `BackupMigracao.exe` (or the portable `.exe`), click **PT | EN → EN** at the top to switch to English, then:
1. **Back up** on the old computer: choose the disk and answer the questions. The size is measured before copying.
2. **Restore backup** on the new computer: choose **[1] EVERYTHING**.

**Linux:** run `bash BackupMigracao.sh`, choose **[5]** to switch to English, then **[1] Back up** or **[2] Restore**. The scripts also accept `--idioma en`.

## Highlights

- Destination disk selection and **free space check before copying**.
- **Operating system detection** on each disk (Windows, Linux, macOS, or none).
- **Automatic reinstallation**: `winget` on Windows; `apt`/`dnf`, Flatpak and Snap on Linux. Anything missing goes to `PROGRAMS TO INSTALL MANUALLY.txt` on the Desktop.
- **Windows → Linux migration**: the Linux restore accepts Windows backups (personal files and Wi-Fi).

## Limitations

- Programs are reinstalled, not copied. Browser passwords on Windows are encrypted per machine, so use account sync instead.
- Linux packages cannot be moved between Ubuntu/Debian and Fedora (Flatpak and Snap can).
- FAT32 drives cannot hold files larger than 4 GB.

The rest of this wiki is in Portuguese. The guides in English are also in the project: `windows/README-EN.txt` and `linux/README-EN.txt`.
