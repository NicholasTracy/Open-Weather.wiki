# Getting started

## Run the Command Center

You need [Node.js](https://nodejs.org/) 20 or newer.

```bash
git clone https://github.com/NicholasTracy/Open-Weather.git
cd Open-Weather/software
npm install
npm run dev
```

The app opens on your computer. Pin a location to see radar, satellite, alerts, and the 10-day outlook when you have internet.

## Windows installer

Maintainers publish installers on the [Releases](https://github.com/NicholasTracy/Open-Weather/releases) page.

To build one yourself:

```bash
cd software
npm run dist:win
```

The setup file is written to `software/release/`. Windows may warn because the installer is not code-signed yet. See [Troubleshooting](Troubleshooting).

## Home stations

Hardware and print files are still coming back into the repo. You can use the app without a station. Print material notes are in [Issue #1](https://github.com/NicholasTracy/Open-Weather/issues/1).
