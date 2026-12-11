Configured-ID update: checks include the compiled application-ID fallback, blank configuration fallback, explicit configuration overrides, and remembered-sign-in defaults. Real account sign-in and application approval remain unverified.

V2.2 release compilation and native window startup/clean-close checks also passed. No real account or game session was used in the smoke check.

# V2.2 validation — 4 November 2026

All 16 local checks passed. Modern and legacy installation checks now also verify a cached offline install with zero HTTP requests, cached player identity, an inert offline token, and failure on missing client files without network repair. Additional checks cover offline catalog/missing-cache behavior, invalid offline profiles, bundled ID configuration, protected profile deletion, and explicit entitlement denial. The real sign-in flow still requires an approved application ID; real sign-in and gameplay were not tested.

The notes below describe earlier V2/V2.1 verification; their offline implementation statements are superseded by ACCOUNTS-AND-OFFLINE.md.

# V2 validation — 4 November 2026

V2.1 UI update: solution and release build passed without warnings or errors. Navigation now includes Account help; client-ID entry is collapsed under developer settings. Existing launcher service tests remain applicable; no new authentication or offline-launch implementation was added.

## Passed

- Release compilation: no warnings or errors.
- Native Windows application startup and live version-list rendering.
- Visual inspection of Java and Settings pages. Text inheritance was corrected so light action buttons and the version-type selector have readable text.
- Official catalog request: 922 versions, including releases, snapshots, old alpha, and old beta.
- Live metadata and metadata-hash verification for eight representative entries: 26.3, 26.4-snapshot-7, a1.2.6, b1.8.1, 1.7.10, 1.12.2, 1.20.1, and 1.21.1.
- 12 automated local checks:
  1. Relative path containment, traversal rejection, alternate streams, absolute paths.
  2. Official download host validation and lookalike host rejection.
  3. Java version parsing for 8, 17, 21, and 25.
  4. Windows, architecture, feature, and ordered allow/disallow rules.
  5. Download integrity, verified-file reuse, corrupt-file cleanup, cancellation.
  6. Native archive zip-slip rejection.
  7. Modern fake installation: client/library/native/assets/log config and launch arguments.
  8. Legacy fake installation: virtual/resource assets and legacy launch arguments.
  9. Full fake Microsoft device flow through pending authorization, Xbox, XSTS, Minecraft, entitlement, profile, and refresh-token rotation.
  10. Windows Credential Manager save/read/delete round trip with a disposable fake token, removed after the test.
  11. Refresh denial guidance and sensitive response redaction.
  12. Sign-in cancellation.

## Not yet verified end to end

- Real Microsoft account sign-in: needs your own approved application ID, which is not available yet.
- Full real Minecraft installation and gameplay: not performed. Local installer integration uses tiny fake files; live checks fetch real metadata only. This avoids downloading large games onto a drive with limited free space.
- Every catalog version: the selector exposes the full official catalog, but eight representative metadata files were tested. Old builds can have runtime/driver incompatibilities, missing upstream files, or unsupported metadata; the UI reports errors rather than claiming universal launch success.
- Bedrock/Preview game startup: launch integration and protocol checks are implemented, but neither game was started during validation. Installation/ownership remain with the official game and Windows app store.
- Self-contained publish and testing on a clean Windows PC: the delivered executable uses the installed .NET 8 Desktop Runtime. The source includes the optional self-contained build command.

## Repeat checks

From the project root:

```powershell
dotnet build .\Blockline.sln -c Release -p:NuGetAudit=false
dotnet run --project .\src\Blockline.Tests\Blockline.Tests.csproj -c Release
dotnet run --project .\src\Blockline.Tests\Blockline.Tests.csproj -c Release -- --live
.\build.ps1
```

The live check contacts only the official catalog and version metadata hosts. It does not use a Microsoft account or start a game.
