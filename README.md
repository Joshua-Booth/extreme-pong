# Extreme Pong

A single-player take on Pong with a few twists. The computer speeds up as you score, the level and background change at 5, 15 and 25 points, and your high score is saved.

[Play it in your browser](https://extreme-pong.joshuabooth.workers.dev).

Note: it needs a keyboard, so it won't work on a phone or tablet.

![Extreme Pong Preview](preview.PNG)

## Controls

- W and S, or the up and down arrows, move your paddle.
- P pauses and continues.
- Escape goes back to the menu in a browser, and quits the desktop app.

## Setup

Install Unity 6000.6.12f1 through Unity Hub, with Web Build Support, then open this folder as a project. Then install the commit hooks and Wrangler:

```sh
pnpm install
```

## Build for the web

With the Unity CLI, which Unity Hub installs:

```sh
unity build . --profile WebGL --output-path Build/web
```

Or in the editor, open File > Build Profiles, pick the WebGL profile and select Build.

To play the last build locally:

```sh
unity build run .
```

## Deploy

The game is hosted on Cloudflare Workers. Build for the web, then:

```sh
pnpm wrangler login # once
pnpm run deploy
```

## Build for desktop

Open File > Build Profiles, pick macOS or Windows and select Build.

## Authors

- [Joshua Booth](https://github.com/Joshua-Booth)
- [Latrey Liu Chan](https://github.com/Unknown9927)
