# Changelog

## 1.0.10

- Bundle static arm64 BusyBox 1.38.0 with `httpd`/CGI and `wget` applets for the Magisk Action WebUI.
- Include the corresponding upstream source archive and GPL license material.

## 1.0.9

- Detect top-app game-engine processes when Android reports a non-game focused package, fixing missed Unity foreground sessions on affected builds.

## 1.0.8

- Refresh the WebUI with a cleaner, more professional dashboard layout and improved mobile styling.

## 1.0.7
- Fix the optional network latency probe reporting the minimum RTT as the average.
- Support both `rtt` and `round-trip` ping summary labels.

## 1.0.6

- Add a searchable installed-app list with a one-tap add action for each package.
- Mark apps already on the game watchlist and show list loading/search status.

## 1.0.5

- Bump the module release version; no functional changes.

## 1.0.4

- Fix adding package patterns containing the documented `?` wildcard through the WebUI.

## 1.0.3

- Improve foreground package parsing for more Android 10-15 `dumpsys` layouts.
- Show the detected foreground app in the Live Session card while the daemon is waiting.
- Include foreground detection status and package tracking information in the WebUI API.

## 1.0.2

- Detect foreground games by recognized game-engine libraries, even when their package is not in `games.list`.
- Apply the same engine-based detection in the `/proc` top-app fallback.
- Continue ignoring unlisted apps that do not use a recognized game engine; existing watchlist detection is unchanged.
