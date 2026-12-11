# Preconfigured sign-in update

Application ID `71a79a90-1584-4dc7-bea9-62794c45d1b9` is included in launcher-config.json and as a compiled fallback, so players do not need to enter it. A previously saved explicit developer ID still takes priority. No account password or client secret is bundled.

New installations remember sign-in by default using Windows Credential Manager. Existing saved preferences are respected; existing users who disabled remembered sign-in can enable it in Settings. Microsoft may require sign-in again after revocation, expiry, or account-policy changes. The application's Minecraft Services approval is not verified by bundling its ID.
# Blockline V2.2 — accounts and offline play

Read **ACCOUNTS-AND-OFFLINE.md** for sign-in setup and offline instructions.

## Run the compiled app

Extract the Windows ZIP and open `Blockline.exe`, keeping its DLL and runtime configuration beside it. The build requires the .NET 8 Desktop Runtime for Windows x64, installed on the development PC. It includes no Minecraft game files or Java runtime.

Close earlier launcher versions before using V2.2 so they do not overwrite shared settings. Your existing profiles and game folder are reused from `%LOCALAPPDATA%/BlocklineV2/settings.json`.

## What's new

- Microsoft account panel with device-code sign-in, sign-out, saved-session refresh, and offline readiness.
- A developer can supply an approved public application ID once in `launcher-config.json`. The supplied application ID is bundled automatically. Minecraft Services approval for that ID has not been verified.
- Java Offline mode saves the switch across restarts, reads only the cached version catalog, verifies installed files without network calls, and launches using a previously verified real player identity.
- Protected offline profiles store name, UUID, app ID, and verification time in Windows Credential Manager. They contain no online access token. Sign-out removes the profile; disabling profile saving forgets it.
- Bedrock and Preview launch without a Blockline account. The local-play button opens the installed game; Windows/Minecraft retain control of licensing and offline availability. It does not force the game offline.

The official Java version catalog, download/repair service, isolated profiles, Java detection, and Horizon interface remain. The custom mod loader is not implemented.

## Important limits

Java offline play needs a successful prior **Blockline** sign-in and a complete local installation. No arbitrary username mode or official-launcher token import is included. The official launcher cannot initialize Blockline's offline eligibility.

This means a new installation cannot initialize offline play until the developer's Microsoft application registration and API access are ready. Sign-in protocol tests use fake responses; real account login and real gameplay remain untested here.

Blockline's offline path makes no HTTP calls, but it does not firewall the Java game or Bedrock app. Online authentication and services require connectivity and a valid sign-in.

All versions in Mojang's published catalog can be selected; missing/lost historical builds outside that catalog are not supplied. Not every historical version or driver/runtime combination has been tested.

## Start coding

Open `Blockline.sln` in Visual Studio with .NET desktop development, or open this folder in VS Code with C# tooling. Use .NET 8 SDK or a compatible newer SDK on Windows.

```powershell
dotnet run --project .\src\Blockline\Blockline.csproj
.\build.ps1
```

The compiled output goes into `release`. The build script copies the public launcher configuration from the source root, so edit that source JSON before rebuilding if you need to retain a configured ID.

Optional larger build including .NET:

```powershell
.\build.ps1 -SelfContained
```

## Source map

- `MainWindow.xaml`: interface, account panel, Offline mode switch.
- `MainWindow.xaml.cs`: account and launch orchestration.
- `Core/MicrosoftAuth.cs`: device-code, Xbox, Minecraft entitlement/profile flow.
- `Core/OfflineProfiles.cs`: protected verified offline player identity.
- `Core/LauncherConfiguration.cs`: bundled public application ID.
- `Core/MojangService.cs`: catalog/downloads, strict offline-only file checks.
- `Core/GameInstaller.cs`: libraries, assets, natives, local verification.
- `Core/JavaLauncher.cs`: runtime detection and separate online/offline arguments.
- `Core/BedrockLauncher.cs`: Windows app-link launch.

`CODE-WALKTHROUGH.md` explains the original launcher flow; `ACCOUNTS-AND-OFFLINE.md` explains the V2.2 additions. `VALIDATION.md` records checks and limits.

## Tests

```powershell
dotnet run --project .\src\Blockline.Tests\Blockline.Tests.csproj -c Release
dotnet run --project .\src\Blockline.Tests\Blockline.Tests.csproj -c Release -- --live
```

The local checks use fake HTTP and disposable fake credentials, removed after testing. The optional live checks fetch only official catalogs/metadata, not complete games.

Independent project, not affiliated with Mojang or Microsoft. Minecraft binaries are fetched from official services at runtime and are not redistributed in this package.
