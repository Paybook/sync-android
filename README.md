# sync-android

> **This repository is no longer maintained.** It has had no functional changes since 2019 and does not build on its own: it depends on an internal `core` module that is not published. Do not use it in new projects.

To integrate Syncfy, call the API directly at `https://opendata-api.syncfy.com/v1`.
Keep your API key on your server and give the app only session tokens.

## Known issues

- The session token is stored unencrypted in the app's private `SharedPreferences`.
- `okhttp` 3.11.0 has a known advisory, fixed in 4.x.
- It targets Android API level 27.
