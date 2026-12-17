# WalterExchange

A small Windows x64 companion for Path of Exile 2. Price checks, Expedition Runeshape combinations, modifier comparisons and crafting estimates run from a native Rust overlay.

**[Download WalterExchange for Windows](https://github.com/sethstiles/WalterExchange-Releases/releases/latest/download/WalterExchange-portable.zip)** · [Release notes and checksums](https://github.com/sethstiles/WalterExchange-Releases/releases/latest)

## First install

1. Download **WalterExchange-portable.zip**. The separate EXE files and update.json are for the updater. No GitHub account is required.
2. Verify the SHA-256 with the publisher through a trusted channel. In PowerShell run `Get-FileHash .\WalterExchange-portable.zip -Algorithm SHA256`. Windows may show an unknown publisher prompt because the executables do not carry an Authenticode certificate.
3. Extract the ZIP into a folder you control. Start **WalterExchange.exe** as a regular user. Keep that folder and launch the same EXE each time.
4. Right-click the gold W in the system tray and choose **Preview sample item** to test without opening the game. Exit from the same menu.

## Updates

Starting with v0.2.0 the app checks GitHub Releases on launch. It verifies a signed manifest and both executable hashes, then prepares updates in the background. Updates take effect the next time you exit and reopen the overlay. There is no standalone update service. The local API follows the overlay’s activated version.

The tray menu shows the current version and provides **Check for updates**. After an upgrade, select **Roll back on next launch** to return to the last working build. Set `auto_update = false` above the profile sections in **Edit settings** to turn off automatic checks. Your settings and personal fonts stay in your Windows profile.

## Use and privacy

**Ctrl+D** checks an item and can capture the visible Expedition combinations in the game window. **Ctrl+Alt+D** uses an advanced item copy. **Ctrl+R** scans Runeshapes. **Ctrl+Alt+V** inspects crafting options. Item checks can replace your clipboard. Recognition runs locally. Market requests use public league and category data. Update checks contact GitHub without sending your items, screenshots, settings or clipboard.

Read the included README, data credits and third-party notices. Estimates depend on market availability and a bundled equipment snapshot. This is an independent, non-commercial tool. It is not affiliated with or endorsed by Grinding Gear Games.

This repository distributes Windows downloads only. GitHub's automatically generated source archives contain the download instructions.
