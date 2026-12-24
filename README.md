<p align="center">
  <img src="assets/banner.svg" alt="Captuwured Edge: clips and screenshots of your games, from your CORSAIR XENEON EDGE" width="100%">
</p>

# Captuwured Edge

The **Captuwured** Edge puts the buttons of [Captuwured](https://github.com/raidoudou/captuwured), the clip and
screenshot app, on your **CORSAIR XENEON EDGE**: save what just happened in your game with one tap, without a hotkey.

It is an **Edge** for [Raidtech Edge](https://github.com/raidoudou/raidtech-edge), the free touch hub for the Xeneon
Edge.

<p align="center">
  <img src="assets/captuwured-demo.gif" alt="The Captuwured Edge on the Xeneon: a clip saved, a screenshot twice as large as the screen, a capture opened large, then the Edge Island on the home screen when a clip is saved" width="100%">
</p>

<p align="center"><sub>Demo with made-up games and captures. <a href="assets/captuwured-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## What it does

- **Clip** keeps the last moments of the game, as long as you set in Captuwured. **Screenshot** takes one.
- **Enlarged screenshots** (hotsampling): ×2, ×3 and ×4 take the game 2 to 4 times larger than the screen. The game has
  to be windowed or borderless; if it does not follow, you get a normal screenshot and the button tells you.
- **Start and stop** the recording. Stop takes a hold, so a stray tap loses nothing.
- **Your latest captures**, with their pictures. Tap one to see it large, then open it on the PC if you want.
- **What is going on**: the game, whether it records, and why when something fails.

In English or French, like the rest of Raidtech Edge.

## Its Edge Island

While another view is on screen, an island shows for 5 seconds when a clip or a screenshot is saved, with its picture,
or says why one was not. Captures taken with Captuwured's hotkeys show too.

## Screens

| The buttons and the latest captures | A capture |
|---|---|
| <img src="assets/ready.png" alt="The Captuwured Edge: Clip, Screenshot, the enlarged ×2, ×3 and ×4, Stop, and the latest captures below"> | <img src="assets/capture.png" alt="A capture shown large, with Open on the PC and Close"> |
| **With Captuwured 0.1.3** | **Captuwured closed** |
| <img src="assets/app-0.1.3.png" alt="The same view without the enlarged screenshots: Clip, Screenshot and Stop"> | <img src="assets/closed.png" alt="The Edge says Captuwured is not running, and what to check"> |

## Install

1. Install [Captuwured](https://github.com/raidoudou/captuwured/releases/latest) on the PC. The Edge works from its
   version 0.1.3; the enlarged screenshots need its version 0.1.4.
2. Install [Raidtech Edge](https://github.com/raidoudou/raidtech-edge) (Raidtech Edge Hub **0.16.0 or newer**).
3. On the Xeneon, open the **Store**, find **Captuwured**, tap **Install**, then open it.

It connects by itself. If it says Captuwured is not running while it is, check that **Control from other devices** is on
in Captuwured's Settings, under General.

## Logo

<p>
  <img src="assets/logo.svg" width="96" alt="Captuwured Edge logo">
</p>

Captuwured's own mark, two halves of a ring that turn into each other. In color in the Edges app and the Store; in one
color (`logo-mono.svg`, `currentColor`) in the dock and on the home screen.

## Privacy

The Edge talks to Captuwured over a named pipe of your Windows user: nothing goes on the network. It asks for a capture
by its number and gets a preview; your files stay where Captuwured put them, and the Edge never sees their path.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) for this Edge. Captuwured has its own license (GPL-3.0-or-later). CORSAIR XENEON EDGE belongs to its owner.
