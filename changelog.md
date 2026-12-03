# Changelog

## 1.0.2

- Detect foreground games by recognized game-engine libraries, even when their package is not in `games.list`.
- Apply the same engine-based detection in the `/proc` top-app fallback.
- Continue ignoring unlisted apps that do not use a recognized game engine; existing watchlist detection is unchanged.
