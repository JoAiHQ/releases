# JoAi Releases

Build and release artifacts for [JoAi](https://joai.ai). Download the latest version from [Releases](https://github.com/JoAiHQ/releases/releases).

## JoAi desktop

`build.yml` builds the JoAi desktop app (Tauri) and publishes its signed updater artifacts to Releases. The app reads its update manifest from `api.joai.ai/app/version`.

## JoAi Rune apps

`apps.yml` builds packaged desktop releases for the Rune companion apps (Console and Appointments):
- triggered automatically from `JoAiHQ/apps` tags `console-v*` and `appointments-v*` via that repo's `publish-desktop.yml`, or manually with `workflow_dispatch`;
- publishes artifacts under the `<app>-v<version>` GitHub Release;
- signs a `rune-update` `latest.json` manifest with the `RUNE_UPDATE_SIGNING_KEY` secret and commits the stable feed to `apps/<app>/latest.json` on `main`.

The packaged apps check `https://raw.githubusercontent.com/JoAiHQ/releases/main/apps/<app>/latest.json` and apply verified updates on quit/restart.
