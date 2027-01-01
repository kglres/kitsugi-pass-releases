# Kitsugi Pass

A password manager for a few people who trust each other, on a server you run yourself. Logins, cards, notes and one-time codes are locked on your own device before they are sent, so the server never sees them.

> **This is a beta for made-up passwords only.** Nobody independent has reviewed the encryption yet.

**[Get the newest version](https://github.com/kglres/kitsugi-pass-releases/releases)**

| What | File |
| --- | --- |
| The server, which everything else needs | `Kitsugi-Pass-Server` |
| The app for Windows, 64-bit | `Kitsugi-Pass-Setup` |
| The extension for Chrome, Edge and Brave | `Kitsugi-Pass-Extension-Chrome` |
| The extension for Firefox | `Kitsugi-Pass-Extension-Firefox` |

macOS and Linux apps come later.

## Set it up

1. **Server:** you need Docker with Compose, on a 64-bit Intel or AMD computer. Unpack the file and follow the `README.md` in it. The server shows a link for the first account, and the web vault is at the server's address.
2. **Windows app:** run the installer. It isn't signed yet, so Windows shows a warning. Choose **More info**, then **Run anyway**.
3. **Chrome, Edge, Brave:** unpack the extension into a folder of its own that you keep. Open `chrome://extensions`, turn on Developer mode, press **Load unpacked** and choose the folder.
4. **Firefox:** open `about:debugging`, choose **This Firefox**, then **Load Temporary Add-on**, and pick the zip file. Firefox removes it when it closes.

The app and the extension ask for the server's address once.

This repository holds the releases only.
