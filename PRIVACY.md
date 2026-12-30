# Fetch Integration: privacy policy

Last updated: December 30, 2026

Fetch Integration is a Microsoft Edge extension that hands downloads to Fetch, a download manager installed on the same Windows computer.

**The developer does not receive any of your data.** The extension has no server, no analytics, no advertising and no account. It talks only to the Fetch app on your own computer, through Edge's native messaging.

## What the extension uses, and why

| Data | Why it is needed |
|---|---|
| Addresses, methods and headers of web requests | To continue a download outside the browser exactly as the site expects it. They are kept in memory only, for up to 90 seconds, and may include cookies and sign-in headers. For form submissions no headers are kept, and a one-way hash of the address is kept until the browser session ends, so that a form is never sent twice. |
| Cookies and sign-in headers of the site you download from | So that downloads that need your signed-in session keep working. They are passed to Fetch only for a download, video or audio file that is sent to it. |
| Address and title of the page | To send the right referrer, to name the file, and to apply the sites you excluded. |
| Addresses of video and audio files loaded by an open tab | To list them in the extension's popup. The list is cleared when you leave the page or close the tab. |
| Magnet links you click | To start the torrent in Fetch. |
| Your settings (capture on or off, excluded sites, minimum size, quality) | Saved in the browser's local storage. |

InPrivate windows are not supported and nothing is read from them.

## What happens to it

- Download details are passed only to the Fetch app on your computer.
- Fetch stores what it needs to resume a download under your Windows profile. Headers and cookies are encrypted there with Windows data protection (DPAPI) for your user account. While a video that needs a signed-in session is downloading, its cookies are also written to a temporary file, which is deleted when the download ends.
- Fetch connects to the sites you download from, and to torrent peers for torrents you start.
- Data is never sold, shared with third parties, or used for anything other than carrying out your downloads.

## Removing your data

Remove the extension in `edge://extensions` to delete its settings. Remove downloads in Fetch, or delete the folder `%LOCALAPPDATA%\Fetch`, to delete what the app stored.

## Contact

Open an issue in this repository.
