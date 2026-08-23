# Troubleshooting

The full list lives in the repo so it stays next to the code:

**[TROUBLESHOOTING.md](https://github.com/NicholasTracy/Open-Weather/blob/master/TROUBLESHOOTING.md)**

Quick checks:

- **App will not start** — Node 20+, `npm install` in `software/`, close an old Open Weather window
- **Radar empty** — need internet for NOAA / NWS pictures; hydrometeor view hides clutter; dry air can look empty
- **Outlook or alerts missing** — those need a network connection to Open-Meteo and NWS / NOAA
- **Windows unknown publisher** — the installer is not signed yet; use More info → Run anyway if you trust the build
- **Station missing** — pairing is not finished; the pin still works for public weather

Still stuck? Open a [Bug report](https://github.com/NicholasTracy/Open-Weather/issues/new/choose).
