# Extreme Pong

A single-player take on Pong with a few twists. The computer speeds up as you score, the level and background change at 5, 15 and 25 points, and your high score is saved. It plays in a browser or as a desktop app.

[Play it in your browser](https://extreme-pong.joshuabooth.workers.dev).

Note: the game needs a keyboard, so it won't work on a phone or tablet.

![Extreme Pong Preview](preview.PNG)

## Controls

- W and S, or the up and down arrows, move your paddle.
- P pauses and continues.
- Escape goes back to the menu in a browser, and quits the desktop app.

## Setup

Install Unity 6000.6.12f1 through Unity Hub, with Web Build Support, then open this folder as a project.

Install the commit hooks once, as commits are checked for gitmoji:

```sh
pnpm install
```

## Build for the web

With the Unity CLI, which Unity Hub installs:

```sh
unity build . --profile WebGL --output-path Build/web
```

Or in the editor, open File > Build Profiles, pick the WebGL profile and select Build.

To play the last build, run this. It serves the build locally and opens it in your browser.

```sh
unity build run .
```

The build is a folder of static files, so any static host can serve it. It's compressed with Brotli and has decompression fallback, so the host doesn't need special headers.

Note: a browser can't load the build from a `file://` URL, so serve it from a local server.

## Deploy

The web build is hosted on Cloudflare Workers as static files. Build for the web first, then upload the `Build/web` folder:

```sh
pnpm wrangler login # once, to sign in to Cloudflare
pnpm run deploy
```

Cloudflare rejects any file over 25 MiB, so keep an eye on the files in `Build/web/Build` as the game grows.

## Build for desktop

Open File > Build Profiles, pick macOS or Windows and select Build.

## Authors

- [Joshua Booth](https://github.com/Joshua-Booth)
- [Latrey Liu Chan](https://github.com/Unknown9927)
