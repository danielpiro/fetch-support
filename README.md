# Fetch support

Fetch is a personal download manager for Windows: files, torrents and web videos. The Fetch Integration extension connects it to Microsoft Edge.

- [Privacy policy](PRIVACY.md)
- [Download Fetch](https://github.com/danielpiro/fetch-support/releases/latest) (Windows 10 or 11, x64)

## Install

1. Install the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) if it is missing.
2. Extract `Fetch-Setup.zip` and run `install-test.cmd`. It installs for the current user, without administrator rights.

Torrents also need [qBittorrent](https://www.qbittorrent.org/), and web videos also need [yt-dlp](https://github.com/yt-dlp/yt-dlp).

To uninstall, run `powershell -ExecutionPolicy Bypass -File install.ps1 -Uninstall` in the extracted folder.

Download only content that you own or have permission to download.
