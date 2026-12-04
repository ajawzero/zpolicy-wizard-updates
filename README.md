# zPolicy Wizard

zPolicy Wizard is a Mac, Windows and Linux app for Zscaler administrators and engineers. It builds best-practice configuration for a Zscaler tenant through Zscaler OneAPI, shows every change before making it, and tests what your policy does to traffic.

zPolicy Wizard isn't an official Zscaler product and isn't supported by Zscaler. It was built by a Zscaler sales engineer for SEs and Zscaler practitioners. It builds on ZeroTrustPanda's ZTP Policy Wizard and ZTP Policy Simulator. Thanks to ZeroTrustPanda and to the contributors whose work reached it through them: Jason Smith (DLP content and the assessment approach, from his Zscaler Made Easy toolkit), Mike Preissner (author of [zs-config](https://github.com/mpreissner/zs-config)) and Alex Bonner (the Client Connector log explorer).

**This repository holds no source code.** It hosts the Mac and Linux downloads (the DMG and the AppImages on each [release](https://github.com/ajawzero/zpolicy-wizard-updates/releases)) and the signed feed both check for updates. On Windows, zPolicy Wizard comes from the Microsoft Store.

![zPolicy Wizard's Home page: the modules, each with what it does and the access it needs](images/zpolicy-home.png)

## What it does

- **Wizards for each product:** Internet Access (ZIA), Private Access (ZPA), Digital Experience (ZDX), Client Connector (app profiles for Windows, macOS, iOS, Android and Linux), AI Guard and Endpoint AI Security. Pick a security tier and compliance frameworks, adjust the rules, review the plan, then see a dry run that lists every write before anything changes.
- **Undo:** every change is recorded, and Undo takes it back, newest first, after checking the tenant still matches.
- **Tenant Analyzer:** read-only best-practice checks with a Secure Score kept run by run. Accept a finding with a reason, or fix it with the wizard (for Endpoint AI, ZDX and AI Guard findings too). Endpoint AI Security's checks are a section of the same page.
- **Endpoint AI Security:** an overview, a baseline of six runtime policies (Shadow IT among them) and an Identity policy, enforcement (both with Undo), and an event explorer.
- **Linux (new in 4.2):** an AppImage for x64 and Arm64 that updates itself; the client secret in Secret Service.
- **Block a Destination (new in 4.2):** enter a site once and block it in every ZIA policy that applies, above what lets it through today, with one Undo.
- **Endpoint AI block tiers (new in 4.2):** block the riskiest patterns, audit the rest.
- **Drop QUIC (new in 4.2):** the ZIA wizard blocks QUIC whenever SSL Inspection is in a run, so inspection can see the traffic; it reuses a rule that already does.
- **Saved reads and runs (new in 4.2):** Config Drift and Tenant Analyzer keep what they read, so you can compare and export after a restart.
- **Diagnostics (new in 4.2):** a local log, never sent, that you can save and attach to a bug report; Report a Bug and Request a Feature by email.
- **Policy Simulator:** ask how a URL, user or app would be handled by your policy and which rule decides, one at a time or in bulk. Its troubleshooting tools: a PAC Analyzer, a Packet Capture Analyzer and a Client Connector log explorer.
- **POV Start and Active POVs:** check a proof-of-value tenant is ready, build the POV step by step, and pick up where you left off.
- **Config Drift:** read a tenant's configuration (ZIA, Client Connector, ZPA, ZDX, AI Guard and Endpoint AI Security) and see what changed since the last read, field by field, and who changed it where the tenant records it.
- **Bulk Rule Manager, Block Page & Logo:** see and delete rules in bulk, and brand the block page.
- **Optional AI help, with your own AI service:** explanations of dry runs, Config Drift, Simulator results, the troubleshooting tools and Tenant Analyzer findings, and a Help search. You see each request before it's sent, with credentials taken out and your tenant's names replaced, and nothing goes until you press Send. Report AI Content… under every answer lets you tell us about a bad one.
- **Connect Another:** keep a second tenant connected beside the first.
- **A built-in Guide:** every setting has an ⓘ that explains it, recommends a choice and says where to find it in the Zscaler Admin Console.

## Privacy and safety

- Nothing changes in your tenant without your confirmation. Apply checks the tenant again first and stops on any difference.
- Your OneAPI client secret is kept in the macOS Keychain, Windows Credential Manager or Linux's Secret Service, never in a file or log. It's sent only to your tenant's Zscaler sign-in service.
- No account, telemetry or analytics. The app talks to Zscaler's own services, the lookups its Simulator tools make when you use them, and, only if you turn on AI help, the AI service you chose.
- A local diagnostic log, on by default and kept for a week, records what the app did and what failed, with tenant names masked and no secrets; the app never sends it.
- Privacy policy: [privacy.html](https://ajawzero.github.io/zpolicy-wizard-updates/privacy.html).

## Requirements and install

- **Mac:** macOS 15 Sequoia or newer, Apple silicon or Intel. Download the DMG from the [latest release](https://github.com/ajawzero/zpolicy-wizard-updates/releases/latest), open it, and drag **zPolicy Wizard** to **Applications**. It's signed with Developer ID and notarized by Apple. zPolicy Wizard checks for updates daily and asks before installing.
- **Linux:** Ubuntu 24.04 LTS (the distribution it's tested on), x64 or Arm64. Download `zPolicy-Wizard-x64.AppImage` or `zPolicy-Wizard-arm64.AppImage` from the [latest release](https://github.com/ajawzero/zpolicy-wizard-updates/releases/latest), make it executable (`chmod +x`) and open it. It needs `fuse3`; a minimal or server install also needs `libice6` and `libsm6`. It checks for updates daily and asks before installing; kept in a folder only you can change, such as your home folder, it updates in place, else it opens the download page.
- **Windows:** Windows 10 version 2004 or newer, or Windows 11, on x64 or Arm64, from the [Microsoft Store](https://apps.microsoft.com/detail/9P22CB5ZXH1S). The Store keeps it up to date.
- A Zscaler tenant with OneAPI client credentials (Zscaler Admin Console › Administration › API › API Clients).

## What's in this repository

- `appcast.xml`, served at https://ajawzero.github.io/zpolicy-wizard-updates/appcast.xml: the signed list of versions the Mac and Linux apps check for updates, with `appcast.xml.signature`.
- Releases: each version's DMG and AppImages, with their SHA-256. Each download is signed with zPolicy Wizard's own update key, which the app checks before installing; the DMG is also signed with Developer ID, which the Mac app checks too.
- `privacy.html`: zPolicy Wizard's privacy policy.
