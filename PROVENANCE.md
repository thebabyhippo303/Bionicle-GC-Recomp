# Provenance

## Game input (not in this repository)

- BIONICLE, GameCube `GVOE69`, SHA-256 of `main.dol`: `98a1ac10e1f2be00b1ab489ee2afd936fc92aaa9982b7ee2d981e6b264a72a9c`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.0

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `bionicle-gvoe69-linux-x86_64.run` | `b5a06d5364b20befd4e2bd0004fce7d0e557e0a755d724098c30881be74b9046` |
| Windows x64 | `bionicle-gvoe69-windows-x86_64.exe` | `b959b6383cafbe660dc657a52c9e3f634da76144941dec178705f0684eba4d37` |
| Android arm64 | `bionicle-gvoe69-android-arm64.apk` | `b67e7d27fbb55140ee88ddc29a9ea12e16f982e34f3a5fa1b9c6d8ce6681f156` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.21` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `3afce85e80091062fe991789825548c9d95c1408` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
