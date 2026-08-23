# Design rules

These rules apply to every pull request.

## 1. Project guidelines

- Local first. No required cloud, account, or subscription.
- If the internet is available, public government and research sources may fill gaps. Name them in plain language (NOAA, NWS, Open-Meteo).
- User-facing text stays simple. Keep protocol names and model IDs out of the main UI unless they help.
- Shared station data, when it exists, must be anonymous. No names, no household data.
- Do not commit secrets, installers, `node_modules`, or editor-only config.

## 2. Using the issues board

- Use a template: bug, idea, or hardware.
- Search first. Link related issues.
- One problem per issue when you can.

## 3. Pull requests from a fork

1. Fork [NicholasTracy/Open-Weather](https://github.com/NicholasTracy/Open-Weather).
2. Create a branch for the change.
3. Push the branch to your fork.
4. Open a pull request against `master`.
5. Fill in the pull request template so reviewers know why the change exists and how you checked it.

CI must stay green. Path labels are applied for you.
