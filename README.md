# Bottlebook downloads

Finished builds of Bottlebook, a desktop tool for a shop: inventory, purchase invoices and shelf price labels.

This page holds only the finished apps. There is no source code and no shop data here.

## Download

Open [Releases](../../releases/latest) and take the file for your computer:

| Computer | File | Then |
| --- | --- | --- |
| Windows 10 or 11, 64-bit | `Bottlebook.exe` | Put it in a folder of your own and open it. There is no installer. It is unsigned, so Windows may warn before running it. |
| Mac with Apple Silicon | `Bottlebook-macOS-arm64.zip` | Unzip it and move Bottlebook to Applications. It is not notarized by Apple, so macOS may block the first launch of a downloaded copy; allow it under System Settings → Privacy & Security. |

Neither needs Python or anything else installed.

## Updates

Bottlebook 0.7.6 and later ask this page at start-up which version is the latest. When there is a newer one, an **Update to …** button appears at the top of the window. Nothing is fetched until you press it. The check can be turned off under **Settings → Updates**.

Your database is not part of the app and is not touched by an update.

## Checking a download

Each file has a `.sha256` file beside it with its SHA-256 checksum.

- Mac, in Terminal, from the Downloads folder: `shasum -a 256 -c Bottlebook-macOS-arm64.zip.sha256`
- Windows, in PowerShell: compare `Get-FileHash .\Bottlebook.exe -Algorithm SHA256` with the checksum file.

The checksum shows that a download arrived whole. It is published on the same page as the app, so it is not proof of who made the file.
