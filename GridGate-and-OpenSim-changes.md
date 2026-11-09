# GridGate and the OpenSim changes behind it

This page explains what GridGate is, how it talks to OpenSim, what it can do today, and every change we made to OpenSim (and to OpenSim's config templates) so that GridGate could work. It covers the work from 2026-10-24 to 2026-11-09.

## Summary

- **What GridGate is.** GridGate is the website of the new DreamGrid launcher (v7). It replaces the old Diva **Wifi** add-on. The name was chosen by the owner on 2026-11-03; on this page "Wifi" and "Diva" mean only the old add-on.
- **Where it runs.** GridGate is an ASP.NET Core site on .NET 10, hosted inside the launcher process (`Launcher/DreamGrid.Launcher`). One process and one port serve the website, the owner's admin pages, the residents' pages and the old DreamGrid "port 8001" endpoints. It runs on Windows and on Debian 12 and 13.
- **How it works with OpenSim.** Mostly *without* changing OpenSim. GridGate drives Robust and the regions through OpenSim's own REST console, calls Robust's normal services, reads and writes the Robust and region databases in MariaDB, and writes the INI files itself.
- **OpenSim changes made for GridGate.** Two new features and three fixes:
  1. **Terms at login** ([PR 23](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/23)): Robust's login asks GridGate whether the avatar must accept the grid's Terms first, and the viewer shows the Terms window.
  2. **`estate reload <id>`** ([PR 39](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/39)): a new region console command, so estate changes made on the website reach running regions without a restart.
  3. **Console lock** ([PR 11](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/11)): the REST console could answer 500 while Robust was still loading.
  4. **GetTexture connector name** ([PR 35](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/35)): `/CAPS/GetTexture/` answered 404 on Linux.
  5. **Web login key no longer logged** ([PR 30](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/30)).
- **Groundwork.** OpenSim itself moved to .NET 10 with SDK-style projects so that it, the launcher and GridGate build as one solution ([PR 1](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/1)).
- **What's left.** Wifi is switched off but still in the tree (Phase 3 removes it). Languages, HTTPS, inventory (IAR) backups and landing regions are not built yet.

## 1. Why GridGate exists

DreamGrid used to be two halves: the Outworldz fork of OpenSim (this repo), and a Windows-only VB.NET launcher whose source we don't have. Its web pages came from the Diva Wifi add-on. Wifi kept real secrets in tracked INI files, had no permission checks in places, and let users run their own HTML "skins".

The new launcher is written in C# and runs on Windows and Debian. Its website, GridGate, rebuilds Wifi's features **one at a time, security first, not copied**. The plan is the work list `docs/superpowers/plans/2026-10-28-wifi-replacement-worklist.md`; the first design is `docs/superpowers/specs/2026-10-24-crossplatform-launcher-v1-design.md`.

Wifi is still in the repo but switched off: the generated INIs set `[WifiService] Enabled = false`.

## 2. How GridGate talks to OpenSim

GridGate was built to need as few OpenSim changes as possible, so that merges from Fred's `Outworldz/DreamGrid-Opensim` stay easy. It uses five channels.

| Channel | What it is used for |
|---|---|
| **OpenSim's REST console** (localhost only, generated user and password) | Everything a person would type at a console: `create user`, `set user …`, `reset user …`, `kick user`, `login status`, `show regions`, `change region`, `load oar`, `save oar`, `terrain fill/load/stats`, `estate create`, `estate link region`, `estate reload`, `link-region` and `quit`. Using the console instead of stdin means Robust and the regions keep running when the launcher restarts; the launcher adopts them again. |
| **Robust's own services** (the private port) | `/auth/plain` to check an avatar's password at sign-in, `/accounts` to look up accounts and user levels, `/grid` for regions. Staff rights come from the Robust `UserLevel` (admin is 200 and up by default; the levels are settings). |
| **MariaDB** (the launcher's private instance) | Things OpenSim has no safe call for. Passwords are written to `robust.auth` with OpenSim's own hash (`md5(md5(password) + ":" + salt)`), because Robust's `setpassword` would need `AllowSetPassword` on the unauthenticated private port. Group rename, charter, member removal and delete are done on the core `os_groups_*` tables, one transaction each. Estates, account removal and inventory takedown also work on the tables. |
| **Generated INI files** | The launcher writes `Robust.HG.ini`, `GridCommon.ini` and each region's `OpenSim.ini`. This is how the viewer's links point at GridGate (see section 4.6). |
| **The port-8001 endpoints** | DreamGrid's older OpenSim patches call an HTTP listener the old launcher ran. GridGate serves the same endpoints on its own port: `POST /dreamgrid/regionready` (a region reports its PID and that it is ready), the `?command=…` API and the Smart Start query on `/`, and the new `/dreamgrid/terms` (section 4.1). `regionready` and `terms` accept only loopback callers. |

## 3. What GridGate does today

The site has two sides with separate sign-in cookies, so a resident's session can never reach a staff page.

**Staff side** (the owner, admins and supervisors):

| Area | What it does | PR |
|---|---|---|
| Setup and dashboard | One-time setup link, first-run checklist, start/stop/restart, logs, Advanced Settings; later a home dashboard with tiles, core service checks and world counts | [2](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/2), [3](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/3), [43](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/43) |
| Regions | Many regions, a world map, OAR library and jobs, Recently deleted, region settings | [7](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/7)–[10](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/10) |
| Owner plans | Plan cards (own grid, Region Server, Connected Server), network step, hypergrid switch | [12](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/12)–[14](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/14) |
| Security | Login throttling per name and per IP, security headers, an audit log, optional TOTP two-factor sign-in, a sessions page | [15](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/15) |
| Email | Provider cards, several accounts in order, an encrypted outbox (MailKit) | [18](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/18) |
| Sign-up approval | Staff approve or deny new sign-ups | [22](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/22) |
| Legal pages and Terms | Terms with versions, a "small fix only" choice, blocking grid login until accepted | [16](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/16), [23](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/23) |
| Viewer splash page | The viewer's login screen shows the grid's own page, built in a block editor with pictures and the grid logo | [24](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/24)–[26](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/26) |
| Groups | List, rename, charter, members, delete; a default group new residents join | [28](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/28) |
| People | Search, edit, reset password, sign out, suspend and delete | [33](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/33) |
| Inventory takedown | Staff see a resident's inventory and take an item down after a copyright or legal notice, without deleting the person | [34](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/34) |
| Hypergrid links and estates | Add, test and remove hypergrid links; rename estates, change owner and managers, move regions, new and delete | [39](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/39) |
| Menu and looks | A grouped staff menu and a Guest pages hub; new looks are in review | [41](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/41), [51](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/51) (open) |
| Support tickets | Residents open tickets; staff answer, get notices and keep them | [45](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/45)–[47](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/47) |

**Resident side** (any confirmed avatar): sign-in, a front page, legal pages, sign-up with bot protection (honeypot, rate limit, a self-hosted proof-of-work puzzle and an optional image CAPTCHA), password recovery, an account page to change password and email, "My regions" for region owners, a Connect page that explains how to set up a viewer, and support tickets ([16](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/16), [19](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/19)–[21](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/21), [42](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/42)).

## 4. OpenSim changes made for GridGate

### 4.1 Terms at login (PR 23, commit `ac478a3e`)

**Why.** The owner decided that grid login is blocked until the current Terms are accepted. Wifi never did this: it only recorded acceptance on the web, in a `TOS` column it added to `GridUser`. Core OpenSim has no Terms check in login.

**What changed in OpenSim.**

- `OpenSim/Services/LLLoginService/LLLoginService.cs`: two new `[LoginService]` settings, `TermsCheckURL` and `TermsPageURL`. When both are set, login asks `TermsCheckURL?id=<avatar>&level=<user level>`. If the answer is `ASK`, the login is refused with reason `tos` and `TermsPageURL` as the message. Firestorm shows that page in its Terms window.
- When the person ticks "I agree", the viewer logs in again with `agree_to_tos`. Login then posts the avatar's ID, level, name and IP to `TermsCheckURL`, and GridGate records the acceptance (in the audit log as "in the viewer").
- `OpenSim/Server/Handlers/Login/LLLoginHandlers.cs` reads `agree_to_tos` from both the XML-RPC and the LLSD login. `OpenSim/Services/Interfaces/ILoginService.cs` gets one new optional parameter, `agreedToTerms = false`, so other callers are unchanged.
- **Fail open.** The check has a 3 s timeout. If GridGate can't be reached, or answers anything but `ASK`, the avatar is let in. A launcher hiccup must never lock the grid out.

**What GridGate does.** `Launcher/DreamGrid.Launcher/LegacyEndpoints.cs` serves `GET` and `POST /dreamgrid/terms`, for loopback callers only. The owner and staff are never asked. A website acceptance counts in the viewer too, and the other way round. The launcher writes the two settings into `Robust.HG.ini`:

```ini
[LoginService]
TermsCheckURL = http://127.0.0.1:<web port>/dreamgrid/terms
TermsPageURL  = http://<host>:<web port>/terms
```

With the settings empty, OpenSim behaves exactly as before.

**Tested.** 2026-11-01, Firestorm 7.2.5 on Windows against a Debian 12 grid: the Terms window showed the page, "I agree" logged in, the acceptance was recorded, and the owner and admins weren't asked. Not yet tried: a grid on Windows, and what Singularity or Cool VL Viewer show for a `tos` reply.

### 4.2 `estate reload <estate-id>` (PR 39, commit `dd3821a7`)

**Why.** GridGate's Estates page writes the estate tables directly (owner, managers, name). Running regions keep their estate in memory, so the change would only show after a restart.

**What changed.** `OpenSim/Region/Application/OpenSim.cs` adds the console command `estate reload <estate-id>`. For every region in that simulator that belongs to the estate, it calls `Scene.ReloadEstateData()` and sends a fresh region handshake to everyone there, so viewers see the change. It prints `Estate <id> reloaded in <n> regions`.

**What GridGate does.** After writing the tables, it sends `estate reload <id>` through the REST console to every running region program.

Not yet done: the owner's Firestorm check (add a manager and see it in the Region/Estate window without a restart).

### 4.3 The console command tree is locked (PR 11, commit `f7f980dc`)

**Why.** On the Debian 12 test, creating the owner avatar failed. The launcher opened Robust's REST console while Robust was still loading services, and services add console commands while they load. Opening a session reads the whole command tree (`Commands.GetXml`) on an HTTP thread with no lock, which threw "Collection was modified", so `StartSession` answered 500. `GetXml` and `FromXml` also briefly take `help` and `quit` out of the tree, so a lookup at the same moment could miss them.

**What changed.** `OpenSim/Framework/Console/CommandConsole.cs`: every access to the tree holds one lock. Command handlers still run outside it, so a slow command doesn't block the console. A test in the Platform tests adds commands on one thread while reading the XML on another; without the lock it fails with the same exception.

This matters to GridGate because the REST console is its main way to control OpenSim.

### 4.4 The GetTexture connector loads on Linux (PR 35, commit `c90902b1`)

`bin/Robust.HG.ini.proto` named `Opensim.Capabilities.Handlers.dll:GetTextureSeverConnector`. Linux file names are case-sensitive and the class name was misspelled, so Robust failed to load it and `/CAPS/GetTexture/` answered 404, while regions still told viewers to use it. Found while looking at faster asset loading through Cloudflare. One line in the template.

### 4.5 The web login key is no longer written to the log (PR 30, commit `4cd7fb7d`)

The XML-RPC login wrote the `web_login_key` at Info level. It is commented out, as upstream OpenSim has it. Found in the security review of the sign-in work.

### 4.6 Config template changes

These are changes to the INI templates and to what the launcher writes, not to OpenSim's code.

| Setting | Value written by the launcher | Why |
|---|---|---|
| `[GridInfoService] welcome` | GridGate's `/welcome` page | The viewer's login screen shows the grid's splash page. |
| `[GridInfoService] register` | GridGate's sign-up page | The viewer's "create account" link. |
| `[GridInfoService] password` | GridGate's forgot-password page | The viewer's "forgot password" link. `AllowSetPassword` stays off. |
| `[LoginService] TermsCheckURL`, `TermsPageURL` | See 4.1 | Terms at login. |
| `[RegionReady] alert_uri` | `http://127.0.0.1:<web port>/dreamgrid/regionready` | Regions report their PID and readiness to the launcher. |
| `[Network] ConsoleUser`, `ConsolePass`, `ConsolePort` / `console_port` | Generated per install | The REST console the launcher drives. Robust reads `ConsolePort`, regions read `console_port`. |
| `[WifiService] Enabled` | `false` | Wifi is off while GridGate takes over. |
| `[Network] XFFTrustedProxies` (commented out) | — | Added to the templates in PR 30 after upstream changed which proxies `X-Forwarded-For` is trusted from. |

The register, password and Terms lines are written only where this computer runs the grid's staff pages. The launcher's own MariaDB passwords are generated per install, and the live Wifi INIs that held real secrets were taken out of git in [PR 11](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/11), with a gitleaks secret scan added to CI.

### 4.7 Groundwork: OpenSim on .NET 10 (PR 1)

So that OpenSim, the launcher and GridGate build as one solution on Windows and Linux:

- Prebuild was retired; every project is an SDK-style `.csproj` targeting `net10.0`, with the same assembly names and output to `bin/`, so Mono.Addins plugin loading is unchanged (`78bbb63d`).
- .NET 10 removed `BinaryFormatter`. It is restored through the compatibility package, registered at start-up in `OpenSim/Region/Application/Application.cs` and `OpenSim/Server/ServerMain.cs` (`9c022406`, `86d7dea6`).
- A cross-platform OpenSim smoke test, `tests/DreamGrid.Smoke`, starts Robust and a region on both systems (`86d7dea6`).

## 5. What we chose *not* to change in OpenSim

Each of these could have been an OpenSim patch. They were done in GridGate instead, to keep the fork close to Fred's.

- **Passwords.** Written to `robust.auth` by the launcher with OpenSim's hash, not through Robust's `setpassword`, which would need an open, unauthenticated switch on the private port.
- **Group admin.** Wifi's `1DivaOpenSimServices` added rename, delete and remove-member to groups, with no permission checks. GridGate does those three on the core tables, admin-only and audited. The Diva module goes in Phase 3.
- **Hypergrid links.** GridGate checks the address (http or https only) and fetches the other grid's `get_grid_info` itself first (10 s, 64 KB, no redirects, public addresses only, checked at connect time), then lets Robust make the link with its normal `link-region` command.
- **Landing regions** (not built yet). The plan is for the launcher to write OpenSim's own `Region_<name> = "DefaultRegion, DefaultHGRegion, FallbackRegion"` lines, with no code change.

## 6. Older DreamGrid hooks that GridGate reuses

These are in this fork from before GridGate (2025 to September 2026). They were made for the old launcher. GridGate only serves the endpoints they call.

| Hook | Where | What GridGate does with it |
|---|---|---|
| Region PID report | `OpenSimBase.NotifyDreamGridOfPidFireAndForget` | Learns each region program's PID early, so it can adopt running regions after a restart. |
| Region ready alert | `RegionReadyModule` | Knows when a region is ready for logins. |
| Smart Start query | `SmartStartAltClient`, `GridService`, `GatekeeperService` | Smart Start is off in generated INIs; if asked, GridGate answers "no redirect". |
| `admin_get_dreamgrid_identity` | `RemoteAdminPlugin` | An identity call for the old launcher's start-up port scan. |
| Minimum viewer version cache | `ClientVersionCache` | Not used by GridGate yet. |

## 7. OpenSim changes in the same period that were *not* for GridGate

So nobody mistakes them for GridGate work:

- **Fred's V7 merge** ([PR 31](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/31)): the hypergrid inventory gate (`HGTravelGateInventoryService`, which serves `/xinventory` only while the owner is on another grid; on in `Robust.HG.ini.proto`), FSAssets speed-ups, postponed map tiles at region boot, teleport refusal messages, a Smart Start gatekeeper fix, a larger HTTP accept backlog, Janus voice fixes, and a fix so Wifi's login page stopped showing "Regions: 0".
- **OpenSim merge 1** ([PR 30](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/30)): upstream's `X-Forwarded-For` rules, `RegionsAutoRegistration` (kept on, since DreamGrid relies on it), profile picks and PostgreSQL fixes.
- **Physics**: the ubODE start-up fix and the Rapier engine; see [[Physics: ubODE and Rapier|Physics-ubODE-and-Rapier]].

## 8. What's still open

- **Remove Wifi (Phase 3).** Delete the Wifi add-on, its DLLs, `WifiPages-*`, `1DivaOpenSimServices`, jOpenSim and their INI lines; have the Windows installer and the `.deb` delete them from existing installs; move the `GridUser.TOS` values into a launcher-owned table; make sure Robust's storage provider is the core `OpenSim.Data.MySQL.dll`, not `Diva.Data.MySQL.dll`.
- **Terms**: try a grid on Windows and other viewers.
- **Estates and hypergrid links**: the owner's Firestorm checks.
- **Not built yet**: languages (en, de, es, fr, pt, ru first), HTTPS, inventory (IAR) backups, landing regions.
- **New looks** ([PR 51](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/51)) are open for review.
- None of the GridGate OpenSim changes have been offered upstream. The Terms patch and `estate reload` are generic enough that they could be.
