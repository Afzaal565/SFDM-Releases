# SuperFast Download Manager (SFDM)

[Ubuntu releases](https://github.com/Afzaal565/SFDM-Releases/releases) · [Privacy policy](PRIVACY.md) · [Support](https://github.com/Afzaal565/SFDM-Releases/issues)

Send files from Chrome to a desktop queue. Pause transfers, schedule downloads or choose a video format before saving. Available qualities depend on the source. Only download content you have permission to save.

## Install on Ubuntu 24.04 LTS (x86-64)

1. Under Releases, download the .deb installer and SHA256SUMS.txt into the same folder when available. GitHub's automatic source archives contain documentation only.
2. Open a terminal in that folder. The following command verifies the installer before installation.

```sh
sha256sum -c SHA256SUMS.txt && sudo apt install ./SFDM-1.5.0-linux-amd64.deb
```

3. Open SuperFast Download Manager from Applications as your normal user. Use **Add link** for a direct file without Chrome.

## Connect Chrome

Click **Register Chrome** in the desktop app. Enable the SFDM extension in Chrome and refresh existing tabs. Look for **Connected** in the popup. Right-click a public file link to send it to SFDM. Check the desktop queue for progress. For supported videos, hover over the player and select a format. Media processing may require FFmpeg and an up-to-date yt-dlp installation.

**Connection problems?** Close older copies of SFDM, reopen the installed version, register Chrome again and restart Chrome. Automatic interception is optional. Each Chrome profile has its own settings, but the desktop queue is shared.

## Support

Open an issue with your OS, Chrome and SFDM versions, steps to reproduce and a redacted error message. Issues are public. Never share private links, account information, cookies or unedited logs.
