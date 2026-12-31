# Wade’s Games

[Browse the free game collection](https://games.byronwade.com/) · [Watch gameplay trailers](https://games.byronwade.com/trailers/)

Choose a game to see footage, controls and installation instructions. All four are free to play.

| Game | Where to play | Current release |
| --- | --- | --- |
| [Hollowveil](https://games.byronwade.com/games/hollowveil/) | Windows x64 · Solo or local co-op | [War Alpha 5.3.1](https://github.com/byronwade/bowden-spratt-games/releases/tag/hollowveil-5.3.1) |
| [Dead Frequency](https://games.byronwade.com/games/dead-frequency/) | Windows · WebGPU · [Play in browser](https://dead-frequency-play.pages.dev/) | [Offline playtest](https://github.com/byronwade/bowden-spratt-games/releases/tag/dead-frequency-10d5fca6db) |
| [Bannerwake](https://games.byronwade.com/games/bannerwake/) | Windows x64 · Solo or LAN | [Standard and Council editions](https://github.com/byronwade/bowden-spratt-games/releases/tag/bannerwake-e85ffc9656) |
| [Rebuzzle](https://games.byronwade.com/games/rebuzzle/) | Web · iOS via TestFlight | [Play the daily puzzle](https://rebuzzle.byronwade.com/) |

## Where to play

Hollowveil, Dead Frequency and Bannerwake are free Windows playtests. Steam, Linux and macOS are coming soon. The Dead Frequency download opens in Chrome or Edge with WebGPU and works offline after extraction.

Play Rebuzzle on the web, or open your invitation on iPhone to install the iOS build through [TestFlight](https://testflight.apple.com/).

## Download a game

On the [release page](https://github.com/byronwade/bowden-spratt-games/releases), choose the ZIP named after the game. The automatic source archives contain only the notes in this repository. Extract the entire game ZIP to a new folder. Read the release notes before starting and back up saved games before changing versions.

## Verify a download

The SHA-256 file beside each ZIP identifies that exact package. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath .\filename.zip` with the downloaded name and compare the result to the checksum. If they differ, discard that copy.

The builds are offered free of charge for play. Each game retains its own rights and bundled third-party notices. Game source, development tools and player saves are excluded.
