V2.2: the developer can now configure the approved public application ID once in launcher-config.json beside Blockline.exe. The package includes the developer-supplied public application ID automatically. See ACCOUNTS-AND-OFFLINE.md for offline readiness and sign-in steps.

# Set up Microsoft sign-in for your own client

**This is a launcher developer guide. Players should not need to register an application.** Blockline's developer must configure and obtain access for the launcher before ordinary direct sign-in can work. Until then, the Account help page points players to the official Minecraft Launcher. Signing into the official launcher does not import a session into Blockline.

V2's sign-in code is in `src/Blockline/Core/MicrosoftAuth.cs`. The developer-supplied public application ID is bundled. There is no client secret, and Microsoft application/API approval has not been verified.

## 1. Register your application

Use Microsoft's [application registration instructions](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app). You need access to an appropriate Microsoft Entra tenant and permission to register an application; Microsoft's current registration prerequisites apply.

Create a registration for your launcher that supports **personal Microsoft accounts**. Personal accounts only is suitable for this build; a supported account type that includes both organizational and personal accounts can also allow personal accounts. V2 uses the `consumers` authority, so organizational-only accounts are not supported here.

Record the **Application (client) ID**, a GUID. This public identifier is what goes in Blockline Settings. Do not enter a tenant ID, object ID, password, or client secret.

## 2. Enable the public-client device flow

Under your registration's Authentication settings, enable **Allow public client flows**. The device-code flow does not need a redirect URL in this implementation. Do not create a client secret for a desktop executable.

The code requests `XboxLive.signin offline_access`, waits for the user to authenticate in Microsoft's browser page, and polls for completion. Microsoft's [device authorization flow documentation](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-device-code) explains the polling responses and public-client requirements.

## 3. Obtain Minecraft Services access

Registering an Entra application is separate from approval to use Minecraft Services. A new application can get through Microsoft/Xbox authentication and still be rejected by Minecraft's login endpoint. An HTTP 403 or invalid-app-registration response at that stage requires the application's Minecraft API access to be resolved with Microsoft/Minecraft, not a code change to bypass the check.

Use the current Minecraft developer/support access process for your application. Approval availability, process, and timing are controlled by Microsoft. V2 cannot submit or guarantee it. The older Minecraft third-party authentication support article at `https://help.minecraft.net/hc/en-us/articles/16254801392141` did not expose actionable article content during this build, so this guide does not invent an approval form or promise a working signup route.

For protocol reference, an established launcher implements the same [Xbox user authentication stage](https://github.com/PrismLauncher/PrismLauncher/blob/develop/launcher/minecraft/auth/steps/XboxUserStep.cpp) and [Xbox authorization stage](https://github.com/PrismLauncher/PrismLauncher/blob/develop/launcher/minecraft/auth/steps/XboxAuthorizationStep.cpp). These links are protocol references; Blockline's implementation is original C# code.

## 4. Try it in Blockline

1. Put your application client ID in Settings and save.
2. Optionally enable remembered sign-in. That stores the refresh token in Windows Credential Manager for this Windows user.
3. Click Microsoft sign in.
4. Click Open Microsoft sign-in page, then enter the displayed code yourself on Microsoft's website. Never give your Microsoft password to this launcher.
5. Keep Blockline open until Xbox authorization, Minecraft login, ownership verification, and profile lookup finish.
6. Select an installed compatible Java runtime if automatic detection cannot find one, select a Minecraft version, and click Play Java.

V2 requires a Java Edition entitlement and profile, including an active eligible subscription if supplied by the account. Accounts without the entitlement are rejected. Family, age, region, terms, and account restrictions must be resolved directly with Microsoft.

## What has been tested

The complete device-code → Microsoft → Xbox → XSTS → Minecraft → entitlement → profile chain has been tested against fake HTTP responses. Pending authorization, cancellation, refresh rotation, denial, error redaction, and credential storage have been checked. **A real account sign-in has not been tested**, because no approved application ID is available in this project yet.
