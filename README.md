# Kpad

**Free, portable tree-structured notes for Windows.**

A KRALL software project by Roberto Chiminelli.

[Download the latest release](https://github.com/krallsoftware/Kpad/releases/latest) · [Official website](https://kpad.krallsoftware.workers.dev/en/) · [Italiano](README-it.md)

Kpad organizes notes, projects and study material in a tree of branches and sub-branches. Notes can contain formatted text, images and simple editable tables. Archives are stored locally in files chosen by the user.

![Kpad with the English interface and a sample archive](kpad-archivio-1.0-en.png)

## Features

- Organize, move and copy whole branches and sub-branches.
- Work with multiple archives in tabs or separate windows.
- Find and replace within a note, a branch or an entire archive.
- Add formatted text, images and simple editable tables.
- Use optional password encryption and dated backups.
- Compare an archive with another file or a backup.
- Export notes to HTML and Markdown, or print notes and branches.
- Import TreePad `.hjt` files while preserving the note hierarchy. Compatibility with all TreePad formats and editions is not claimed.
- Choose an English or Italian interface. Language changes take effect after a restart.

![A Kpad note containing a table and an image](kpad-tabelle-immagini-1.0-en.png)

## Download and run

1. Open [Releases](https://github.com/krallsoftware/Kpad/releases/latest).
2. Download the Windows x64 ZIP attached to the release.
3. Extract it into a writable folder and run `Kpad.exe`.

**Requirements:** Windows 10 or 11, x64, with .NET Framework 4.5 or later. Kpad itself requires no installation. The .NET Framework runtime is a Windows prerequisite and is not included in the ZIP.

The release ZIP contains Kpad, help, sample archives and license notices. The automatically generated GitHub source archives contain this repository's documentation, not the application source code or the runnable Windows package.

## Notes, settings and updates

- Save `.rnt` archives in the location of your choice. Dated backups are created beside the archive.
- Kpad stores settings and session information beside its executable in `Kpad.settings.json` and `Kpad.state.json`.
- To update an existing copy, close Kpad, back up your files, and replace `Kpad.exe` while preserving your archives, backups and settings.
- The optional `.rnt` file-association command changes the current user's Windows file associations; it is not required for normal portable use.
- Resize large images before inserting them and split large collections across several archives.

See the [quick guide](quick-guide-kpad.txt) for more information. PDF creation uses an installed PDF printer.

## License

Kpad is **proprietary freeware**, free for personal, professional and commercial use. Donations through the official website are optional and do not unlock additional features.

Use and redistribution are governed by the [KRALL Freeware License 1.0](LICENSE.txt), with an [English translation](LICENSE-en.txt). Redistribution and modification remain reserved unless authorized by the copyright holder or permitted by mandatory law. This is not an open-source release.

See [component and artwork notices](THIRD_PARTY_NOTICES-en.txt).

Copyright © 2026 Roberto Chiminelli. KRALL software is the project's public name, not a separate company.

## Support

For questions or reproducible bug reports, open an [issue](https://github.com/krallsoftware/Kpad/issues) or email **krallsoft.info@gmail.com**. Include your Kpad and Windows versions and the steps needed to reproduce the problem. Use sample data when reporting a problem; do not attach archives containing personal information.

[Official website in English](https://kpad.krallsoftware.workers.dev/en/) · [Sito ufficiale in italiano](https://kpad.krallsoftware.workers.dev/)
