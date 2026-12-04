# Neon Archiver

Neon Archiver is a browser-based and Electron desktop ZIP utility.

## Features

- **Compress** files and folders into ZIP archives, with selectable compression levels and optional split volumes.
- **Extract** ZIP files and split volumes to a chosen destination.
- **Inspect** archive contents, preview supported files, verify file hashes, and edit archive entries.

## Requirements

- Node.js and npm
- Internet access when running the app, because JSZip is loaded from a CDN
- A Chromium-based browser for direct extraction to a folder in the web version

## Run the web app

From the project directory:

```sh
npm install
npm run dev
```

Open the local URL printed by Vite (by default, `http://localhost:5173`).

Build the production web app with:

```sh
npm run build
```

Preview the production build locally with:

```sh
npm run preview
```

## Run the desktop app

Launch Electron for local development:

```sh
npm run electron
```

Build Windows installers:

```sh
npm run desktop
```

The setup installer and portable executable are written to `release/`. To build an unpacked Windows app folder instead:

```sh
npm run desktop:dir
```
