<img src="screenshots/icon-512.png" width="96" alt="">

# Solitaire

Klondike, FreeCell and Spider, played by tapping, with nothing that moves on its own. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 11 or later.

| | | | |
|---|---|---|---|
| ![Klondike](screenshots/1-klondike.png) | ![FreeCell](screenshots/2-freecell.png) | ![Spider](screenshots/3-spider.png) | ![Settings and games played](screenshots/4-settings.png) |

## Features

- **Tap to move:** a card goes to the best place; tap again to try the next.
- **Undo:** one move at a time, all the way back to the deal.
- **Finish:** one tap puts every card home once the game can be played out.
- **Saved games:** each of the three games stays where you left it.
- **Deals:** draw one or three in Klondike, numbered FreeCell deals, Spider in one, two or four suits.
- **Easy to read:** suits are told apart in gray, and there is a dark mode.
- **No pressure:** no timer and no score, only a count of moves.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Install

Download [solitaire.apk](https://github.com/wanderwildwood/solitaire/releases/latest/download/solitaire.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

No internet permission and no permissions to ask for. No account, no ads and no tracking. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

FreeCell deals are numbered the same as Microsoft's. Icons are from [Material Symbols](https://fonts.google.com/icons) (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
