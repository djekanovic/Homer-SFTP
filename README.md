<p align="center">
  <img src="images/banner.png" alt="Homer, a fast, modern SFTP client for Windows, macOS and Linux" width="100%">
</p>

<p align="center">
  <b><a href="https://github.com/djekanovic/Homer-SFTP/releases/latest">Download</a></b>
  &nbsp;·&nbsp; <a href="#why-homer">Why Homer</a>
  &nbsp;·&nbsp; <a href="#features">Features</a>
  &nbsp;·&nbsp; <a href="#speed">Speed</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
</p>

Homer moves files between your computer and your servers over SFTP. It is quick with large files and with thousands of small ones, opens files in your own code editor, and keeps an SSH terminal right beside your files.

The name comes from the homing pigeon: it knows the way and it delivers.

## Why Homer

Most SFTP clients still look and work the way they did ten years ago. Homer is a new one, written from scratch in Rust, with three goals:

- **Fast.** Many files travel at the same time, and large files do not wait for the server to confirm every piece.
- **Friendly.** One clean window, clear words, and every action a search away with <kbd>Ctrl</kbd>+<kbd>K</kbd>.
- **Never in your way.** A running transfer or a busy terminal does not lock the file list.

## Features

### SSH that stays with your files

Open a terminal on the server you are browsing. Show it beneath the files or give it the full window. It is joined to its connection, so you always know which server you are typing on, and you can keep browsing, uploading and editing while a command runs.

<img src="images/files-and-ssh.png" alt="Local and server files side by side, with an SSH terminal beneath them" width="100%">

### Transfers you can watch, pause and resume

Every file shows its progress, with the total speed and the time left. Pause one file or all of them. If the connection drops, a transfer continues where it stopped.

<img src="images/transfers.png" alt="Four uploads running at the same time, each with its own progress" width="100%">

### Folder sync with a preview

Compare a folder on your computer with one on the server and see exactly what will change before anything does. Sync up, down or both ways, and leave out any file you like.

<img src="images/sync.png" alt="Preview of a folder sync, listing each file that will be copied" width="100%">

### Edit in your own editor

Double-click a file on the server and it opens in your code editor. Save, and Homer uploads it.

### Everything a few keys away

Press <kbd>Ctrl</kbd>+<kbd>K</kbd> (<kbd>Cmd</kbd>+<kbd>K</kbd> on a Mac) and type what you want: a command, a site or a color.

<img src="images/commands.png" alt="The command list, opened with Ctrl+K" width="100%">

### Six colors, light and dark

<img src="images/colors.png" alt="Homer in teal, blue, purple, pink, orange, and black and white, each in light and dark" width="100%">

### And also

- **Sites:** save your servers and open several at once in tabs. Bring your sites over from WinSCP (on Windows) or from your SSH config.
- **Sign in** with a password, a key file, an SSH agent or a two-step code.
- **Safe by default:** passwords are kept in Windows Credential Manager, the macOS Keychain or your Linux keyring. Homer shows you a new server's key first and warns you when a known one changes.
- **Drag and drop** files and folders between your computer and the server, or drop them in from Explorer.
- **Folder sizes:** one click shows how much space each folder takes, subfolders included, right in the Size column. It works over SFTP, so you do not need SSH access.
- **Files:** filter a folder, search on the server, and rename, move, delete or change permissions.
- **Existing files:** replace them, replace only older ones, keep both or skip.
- **Light:** on Windows it is a single program of about 19 MB, with nothing to install.
- **New versions:** Homer tells you when there is one, with a button that opens the download page. To find out, it only asks this GitHub page for the newest version number. You can turn it off in the settings.

## Speed

### Compared with WinSCP

Both programs use the same number of connections. The largest gain comes first.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/speed-winscp-dark.png">
  <img src="images/speed-winscp-light.png" alt="Bar chart of transfer times for Homer and WinSCP, with numbers from the table below" width="100%">
</picture>

| Transfer | Line | Connections | Homer | WinSCP | Homer is |
| --- | --- | ---: | ---: | ---: | --- |
| 250 files of 8 KB, download | 100 Mbit, 40 ms | 4 | 0.66 s | 11.38 s | 17 times as fast |
| 250 files of 8 KB, upload | 100 Mbit, 40 ms | 4 | 0.52 s | 5.18 s | 10 times as fast |
| One 256 MB file, download | 1 Gbit, 40 ms | 1 | 2.32 s | 10.78 s | 4.6 times as fast |
| 250 files of 8 KB, download | 1 Gbit, no delay | 4 | 0.07 s | 0.12 s | 1.7 times as fast |
| Ten files of 26 MB, download | 1 Gbit, 40 ms | 4 | 2.40 s | 4.01 s | 1.7 times as fast |
| 250 files of 8 KB, upload | 1 Gbit, no delay | 4 | 0.08 s | 0.10 s | 1.3 times as fast |
| Ten files of 26 MB, upload | 1 Gbit, 40 ms | 4 | 2.47 s | 3.00 s | 1.2 times as fast |
| One 256 MB file, upload | 1 Gbit, 40 ms | 1 | 5.67 s | 5.87 s | about the same |
| One 64 MB file, download | 100 Mbit, 40 ms | 1 | 5.50 s | 5.59 s | about the same |
| One 64 MB file, upload | 100 Mbit, 40 ms | 1 | 5.57 s | 5.61 s | about the same |

When the line itself is the limit, as with one large file on 100 Mbit, no program can be much faster than another. Homer gains the most when many small files go to a server that is far away.

<details>
<summary>The same transfers with 1 and with 10 connections</summary>

| Transfer | Line | Connections | Homer | WinSCP |
| --- | --- | ---: | ---: | ---: |
| 250 files of 8 KB, download | 100 Mbit, 40 ms | 1 | 0.70 s | 44.34 s |
| 250 files of 8 KB, upload | 100 Mbit, 40 ms | 1 | 0.53 s | 20.73 s |
| 250 files of 8 KB, download | 100 Mbit, 40 ms | 10 | 0.66 s | 4.47 s |
| 250 files of 8 KB, download | 1 Gbit, no delay | 1 | 0.07 s | 0.41 s |
| 250 files of 8 KB, upload | 100 Mbit, 40 ms | 10 | 0.53 s | 2.06 s |
| 250 files of 8 KB, upload | 1 Gbit, no delay | 1 | 0.12 s | 0.33 s |
| 250 files of 8 KB, upload | 1 Gbit, no delay | 10 | 0.07 s | 0.08 s |
| 250 files of 8 KB, download | 1 Gbit, no delay | 10 | 0.07 s | 0.08 s |
| Ten files of 26 MB, upload | 1 Gbit, 40 ms | 10 | 2.34 s | 2.38 s |
| Ten files of 26 MB, download | 1 Gbit, 40 ms | 10 | 2.40 s | 2.44 s |

</details>

### Compared with `sftp.exe` from Windows

`sftp.exe` always uses one connection. Homer ran as it comes, with four.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/speed-sftp-dark.png">
  <img src="images/speed-sftp-light.png" alt="Bar chart of transfer times for Homer and sftp.exe, with the same numbers as the table below" width="100%">
</picture>

| Transfer | Line | Homer | `sftp.exe` | Homer is |
| --- | --- | ---: | ---: | --- |
| 250 files of 8 KB, upload | 100 Mbit, 40 ms | 0.52 s | 41.2 s | 79 times as fast |
| 250 files of 8 KB, download | 100 Mbit, 40 ms | 0.66 s | 41.6 s | 63 times as fast |
| One 256 MB file, download | 1 Gbit, 40 ms | 2.31 s | 5.81 s | 2.5 times as fast |
| One 256 MB file, upload | 1 Gbit, 40 ms | 2.41 s | 5.60 s | 2.3 times as fast |

With one connection only, Homer needs 5.67 s for the last upload, so there the gain comes from using several.

### How it was measured

On 24 December 2026, on one Windows 11 PC, with Homer 0.1.1 and WinSCP 6.7.2 in its factory settings. The server was a test server on the same PC, behind a line held to a fixed speed. The 40 ms delay imitates a server in another country.

Every program was logged in before the clock started, copied the same files, and had each copy checked against the original. WinSCP was run from its command line, which has one connection, so four connections are four WinSCPs that share the files. The numbers are medians. Yours depend on your connection and your server.

## Install

Get the file for your computer from the [latest release](https://github.com/djekanovic/Homer-SFTP/releases/latest).

| System | File | How |
| --- | --- | --- |
| Windows 10 and 11, 64-bit | [`Homer-0.1.2-windows-x64.zip`](https://github.com/djekanovic/Homer-SFTP/releases/download/v0.1.2/Homer-0.1.2-windows-x64.zip) | Unzip it and open `Homer.exe` |
| macOS 11 or later, Apple silicon and Intel | [`Homer-0.1.2-macos-universal.dmg`](https://github.com/djekanovic/Homer-SFTP/releases/download/v0.1.2/Homer-0.1.2-macos-universal.dmg) | Open it and drag Homer to Applications |
| Ubuntu 22.04, Debian 12 or later, 64-bit | [`Homer-0.1.2-linux-x64.deb`](https://github.com/djekanovic/Homer-SFTP/releases/download/v0.1.2/Homer-0.1.2-linux-x64.deb) | `sudo apt install ./Homer-0.1.2-linux-x64.deb` |
| Other Linux with glibc 2.35 or later, 64-bit | [`Homer-0.1.2-linux-x64.tar.gz`](https://github.com/djekanovic/Homer-SFTP/releases/download/v0.1.2/Homer-0.1.2-linux-x64.tar.gz) | Unpack it and run `./homer` |

Homer is not signed yet, so your system asks before it opens it the first time:

- **Windows:** choose **More info**, then **Run anyway**.
- **macOS:** try to open Homer once, then go to **System Settings**, **Privacy & Security** and choose **Open Anyway**.

`SHA256SUMS.txt` in the release has the checksum of every file.

## Status

Homer is at version 0.1.2 and still young. Windows is where it was made and used the most. The macOS and Linux versions are new: each one passes the same automated tests, but few people have used them so far.

The tests run against test servers, one of them OpenSSH, the most common server on Linux. If your server behaves oddly, please [open an issue](https://github.com/djekanovic/Homer-SFTP/issues) and say which server software it runs.

Not there yet: FTP and S3, jump hosts, and dragging files from Homer straight to the desktop or a folder in Explorer.

## License

Homer is free to use, at home and at work. You may share unchanged copies, but not sell them. See [LICENSE.txt](LICENSE.txt).

Homer is not open source at the moment. This repository holds the downloads, the documentation and the issue list.

## Credits

The macOS and Linux versions include the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License) and [Lucide](https://lucide.dev) icons (ISC License). Their license texts come with the download. [THIRD-PARTY.txt](THIRD-PARTY.txt) lists the open source libraries Homer is built with.

The site, servers and files in the pictures are made up.

<a href="https://althunt.io/compare/homer-sftp-vs-winscp" target="_blank" rel="noopener">
  <img src="https://althunt.io/api/badge/homer-sftp-vs-winscp.svg?style=featured&theme=light" alt="Featured on AltHunt" width="168" height="36" />
</a>
