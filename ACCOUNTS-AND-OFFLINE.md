# V2.2 — accounts and offline play

## What works in this build

- Microsoft device-code authentication, Xbox authentication, Minecraft login, entitlement verification, and profile lookup are implemented.
- The developer can configure the launcher's public application ID in `launcher-config.json` beside the executable. Users do not need a client secret or their own app registration. An existing saved developer ID in Settings takes priority.
- Java Offline mode uses a profile saved after a successful Minecraft login and ownership/profile check in Blockline.
- The saved profile contains only the real player name, UUID, application ID, and verification time. Windows Credential Manager protects it for this Windows user. Online access tokens are not stored in the offline profile.
- In Offline mode, the catalog, version metadata, assets, libraries, and client files are loaded and checked from disk. Blockline's installer and authentication code make no network requests. Missing/damaged files produce repair instructions rather than a download.
- The Java offline session preserves the cached UUID and uses an inert `0` access token. It cannot authenticate to online Minecraft services. Blockline does not disconnect Java itself or firewall the game; the game may attempt its own network requests if the computer is connected.
- Bedrock and Preview still open their installed Windows apps without any Blockline login. There is a separate local-play shortcut, with explicit limitations below.

## Microsoft sign-in still needs external setup

**The package now includes the supplied application ID: `71a79a90-1584-4dc7-bea9-62794c45d1b9`. Its Minecraft Services approval has not been verified.** Microsoft controls application registration and Minecraft Services access. The developer must complete that external setup before real direct login can work. This release does not borrow another application's ID, bypass approval, or import credentials from the official launcher.

1. As the developer, register a public-client app supporting personal Microsoft accounts and obtain the required Minecraft API access. See `MICROSOFT-SIGN-IN.md`.
2. Put its application ID in `launcher-config.json` beside `Blockline.exe`:

```json
{
  "MicrosoftClientId": "YOUR-APP-REGISTRATION-GUID"
}
```

   Replace that placeholder with the real GUID. No secret belongs in the file. Alternatively choose Account help → Configure launcher sign-in, enter the ID, and Save settings.
3. Leave Offline mode unchecked and click Sign in with Microsoft.
4. Open the Microsoft page from the device-code panel and enter the displayed code yourself. Wait for the ownership and profile checks to finish.

See Microsoft's [application registration](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) and [public-client device flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-device-code) documentation. App registration alone does not guarantee Minecraft API access.

## Java offline instructions

Before disconnecting:

1. Leave “Save my verified Java profile for offline play on this PC” enabled in Settings and save.
2. Complete a successful Blockline Microsoft sign-in with an account that has Java Edition access. Account help then displays the saved player's name and verification date.
3. Download the Minecraft version you want and install its required 64-bit Java runtime.
4. Enable Offline mode at the top. This setting is saved so the launcher can start offline without trying sign-in or version-catalog requests.

Then select the installed version/profile and click Play offline. All required files must be present. If files are damaged or missing, reconnect, disable Offline mode, and use Download / repair.

An arbitrary typed username is not sufficient. A profile created in the Profiles tab is a game-folder configuration, not an authenticated player identity. Signing into the official launcher does not initialize Blockline's offline profile.

Sign out deletes both Blockline's saved refresh token and offline profile. Turning offline profile saving off and saving Settings also forgets the profile. A later explicit no-entitlement response when refreshing that account removes its saved offline eligibility; a network outage alone does not.

## Bedrock local/offline play

Install and open Minecraft for Windows through the official channels first. In Blockline's Bedrock page, “Open Bedrock for local play” opens that same installed game without a Blockline account. In the game, choose a downloaded local world; online multiplayer and Realms require connectivity.

Windows and Minecraft manage the installed game's license, cached account state, and offline availability. The button does **not** force offline mode, bypass a required game sign-in, change Windows Store permissions, or guarantee that every licensed installation will launch offline. Preview follows the same general limitation. No Bedrock binaries or game files are modified.

## Validation limits

Local tests cover the authentication protocol using fake responses, protected profile persistence, offline file verification with zero HTTP calls, corrupt/missing caches, and separate online/offline argument generation. Real sign-in and real gameplay have not been tested, because an approved application ID is not available here. A compiled executable and source are included; the external registration remains outstanding.
