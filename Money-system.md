# The money system and the work behind it

This page explains GridGate's money system: what the grid's owner can choose, how the parts fit together, how the code was checked before it was switched on, and what each stage of the work added. It covers the work from 2026-11-13 to 2026-11-20.

The full design is [`docs/superpowers/specs/2026-11-13-money-design.md`](https://github.com/ystudy/GridGate-OpenSim/blob/main/docs/superpowers/specs/2026-11-13-money-design.md). The owner's guide to verified regions, visitor money and daily limits is [`docs/money-verification.md`](https://github.com/ystudy/GridGate-OpenSim/blob/main/docs/money-verification.md). The changes to OpenSim's own code are explained, with examples, in the README's [Fixes to OpenSim](https://github.com/ystudy/GridGate-OpenSim#fixes-to-opensim).

## Summary

- **What it is.** GridGate's own money system, so residents can tip a DJ, buy from a vendor, pay for land or rent, and see their balance in Firestorm's status bar. It is GridGate's own code: a ledger and a money service inside the launcher, plus a thin region module. It uses no code from the DTL/NSL Money Server.
- **Four modes.** On the Money page the owner picks **Off**, **Play coins**, **Real coins** or **Gloebit**. Every grid starts at Off.
- **Where it stands.** Play coins and Gloebit can be turned on since 2026-11-19 ([PR 98](https://github.com/ystudy/GridGate-OpenSim/pull/98)). **Real coins stay switched off** until a person, not only the AI reviews, has checked the money code's security and the owner has approved it.
- **How it was checked.** Independent review sessions that didn't write the code checked it in three rounds, and each round's changes were checked again. Then the owner read the reviews and approved play coins and Gloebit.
- **OpenSim fixes.** Building it turned up bugs in how OpenSim itself handles money, mostly around who may let a script spend coins, and how upload, classified and group fees are charged. They are fixed in GridGate's own copy of the OpenSim code, so they are in every GridGate build, whether money is on or not. They are not in the official OpenSimulator code; its developers are welcome to review them and take them into core OpenSim.

## 1. The four modes

| Mode | What it means |
|---|---|
| **Off** | No money. Everything is free, as before. |
| **Play coins** | A currency that isn't real money. New residents get a starting balance (100 by default), and the owner can set a weekly allowance. Games of chance are fine here. |
| **Real coins** (not available yet) | The same coins, bought with real money. Staff add the coins by hand once a payment arrives, with the payment's reference, and a reference can't be used twice. Coins are never cashed back into money. Balances carry over from play coins. Turning it on needs the owner to read and tick a plain statement about the duties of selling coins, and that games of chance with bought coins count as gambling in many places. |
| **Gloebit** | The outside Gloebit service, for grids that want artists paid in real dollars. Gloebit handles the payments and the cash-outs. Only the owner can turn it on or save a Gloebit app. |

Changing mode explains what happens first. GridGate coin balances and Gloebit balances are separate: switching between them keeps both, and a switch back shows the old balances again. A mode change takes effect when the regions restart, and the page offers to restart them.

## 2. How it works

```
 viewer ──UDP──▶ region program ──HTTPS + region key──▶ launcher: money service ──▶ MariaDB `money`
   │             (GridGateMoneyModule:                   (all the rules, the ledger)   (accounts, entries)
   │              passes each action on)                          │
   └──HTTP(S)──▶ launcher website: economy helper ────────────────┘
                 (Firestorm's Buy currency and Buy land windows)
```

### The ledger

- Every coin is in one ledger, in its own database (`money`) with its own database user.
- There is one account per resident and per visitor, plus three system accounts: the **Grid bank**, where coins are created; **Fees**, where fees go; and **Holding**, where a buyer's coins wait while an object or a parcel is delivered.
- Every movement is one entry, written in the same database transaction as the two balance changes. Entries are never edited or deleted; the database itself refuses that.
- Only the Grid bank can go below zero. Its negative balance is the number of coins in existence.
- A **self-check** runs at start-up and once a day: it rebuilds every balance from the entries and checks that the books add up. If anything doesn't match, all payments freeze, the dashboard shows a red notice, and the owner unfreezes after looking.

### The money service

- It runs inside the launcher, on **its own port**, separate from the website. It answers only on the computer itself, or on the LAN for a Grid Asset Server's Region Servers. The money port must never be forwarded on the router.
- It always uses HTTPS, with a certificate made just for money. Regions are given its fingerprint and refuse any other certificate.
- Every region program has its **own key**. The service keeps only a hash of each key and knows which regions each key covers.
- **A key can only charge the people who are really in its own regions.** The money service keeps its own record of where each person is: Robust records where each login starts, and regions report when they hand an avatar to another region and when one arrives. Anything that can't be checked has money switched off for that moment, never guessed. People still travel, chat and build there.
- **Daily limits** cap what can be spent from one person's wallet, what one region program or Region Server can take in, and what one key's objects can pay out. They are rolling 24-hour limits, the owner can change them for one person, program or server, and staff gifts, take-backs and refunds never count.
- Every payment carries a transaction id, so a retry answers with the first answer and never pays twice.
- **Purchases use a hold.** The buyer's coins move to Holding first. Once the object or the land has really been delivered, Holding pays the seller. If delivery fails, or nothing happens within a few minutes, the coins go back to the buyer on their own. So "paid but not delivered" never depends on the seller still having the coins.
- When something is wrong (the database, Robust, a freeze), payments are refused with a short message. Regions, logins and everything else keep working.

### The region module

`GridGateMoneyModule` is a small region module that **decides nothing**: it passes each money action to the money service and shows the answer to the viewer. It covers:

- paying an avatar and paying an object (tip jars, vendors, rental boxes), with the object's fixed pay buttons enforced;
- buying objects (original, copy, contents) and buying land;
- parcel passes;
- script payouts (`llGiveMoney`, `llTransferLindenDollars`);
- the optional upload, classified and group join fees. Fees are held before the action and charged once it has happened, at the price the viewer was shown;
- the balance in the status bar, pushed after every payment and on arrival in a region, and Firestorm's own "You paid…" notices in the resident's language.

Groups hold no coins in this version, so group-owned objects and land can't take payments; the module says so in plain words.

### Script payouts are opt-in

A resident's objects can only pay out after the resident turns on **"My scripts may pay out"** on their My coins page. It is off by default. Each resident also has a daily payout limit. And only the object's owner can give a script permission to spend coins (see section 5).

### The economy helper (Firestorm's Buy windows)

Firestorm's **Buy currency** and **Buy land** windows call the grid's "economy helper". GridGate serves it on the website, sets its address in the grid info and on every region (so visitors' viewers find it too), and answers exactly the way Firestorm reads:

- In play coin mode, Buy currency says these are play coins and how to get them.
- Buy land works, including free land, and says how many coins are missing when the buyer is short.
- The helper moves no money. It checks every caller's session first and is rate-limited.

### Visitors from other grids

- Visitors can be tipped and paid, and can spend what they have. Their wallet stays on this grid.
- **Visitor money** has three choices: Off, **Only grids I list** (the default, with an empty list) and All grids.
- A wallet belongs to an avatar *and* its home grid, so another grid can't reach a visitor's wallet by using their avatar id.

### Several computers: Region Servers

- Money lives only on the **Grid Asset Server**. Region Servers' regions use its money service over the LAN.
- A Region Server **pairs** with the Grid Asset Server using a one-time code from the Money page, and gets a key that covers only its own regions. The owner can remove a paired server, which ends its key at once.
- Regions are **pinned** to the server they belong to. A region that turns up somewhere else, or that a newly paired server lists, waits on the Money page until the owner confirms it.
- On a Region Server, saving a Gloebit app and pointing the server at another grid are for the owner only, and need the owner's two-factor code.

### The pages

- **Money page (staff):** the mode and settings; totals; each person's balance and history; give and take back coins with a reason; freeze one account or all payments; refund an entry; paired Region Servers; every region with ✔ Verified or ✖ and why; visitor money; limits; alerts; the self-check. Every change is in the audit log. Admins and the owner change things, supervisors can look.
- **My coins (residents):** their balance and history, and the "My scripts may pay out" switch with its daily limit.

## 3. How it was checked

The owner set a hard rule before any code was written: **money code must be reviewed and approved as safe before it ships** (design §12).

1. **Tests first.** Before any review, tests had to show that many payments at once never overdraw an account, a repeated transaction id never pays twice, every request without the right key, session or region is refused, a failed delivery returns the coins, the self-check catches a changed balance, and the OpenSim script changes behave as written. The money service's request reading is fuzz-tested.
2. **Independent reviews.** Fresh AI review sessions, which didn't write the money code and didn't see the reasoning behind it, checked it in three areas: the ledger and money service; the region module and the OpenSim changes; and the economy helper, the pages, the mode switch and Gloebit. They built the code, ran the tests and wrote their own throwaway tests.
3. **Three rounds.** Each round's changes were made in their own branches, where the owner had a choice to make the owner decided it, and the next round checked the result again.
4. **The owner's approval.** The owner read the reviews and approved play coins and Gloebit on 2026-11-19 ([commit `8e96f786`](https://github.com/ystudy/GridGate-OpenSim/commit/8e96f786)).
5. **Real coins need more.** Before real coins can be switched on, a human security reviewer also checks the code, and the owner approves again. Real coins sit behind their own switch in the code until then.

Any later change to the money code gets its own check before it ships.

## 4. The work, stage by stage

Each stage was its own branch and pull request. The commit messages say in plain words what each change does.

### Building it (2026-11-13 to 2026-11-14)

| Stage | What it added |
|---|---|
| Design ([`255c41c6`](https://github.com/ystudy/GridGate-OpenSim/commit/255c41c6)) | The money design: the four modes, the ledger, the money service, the region module, Firestorm's side, the threats and the review gate. |
| Plan 1: the ledger and money service ([PR 80](https://github.com/ystudy/GridGate-OpenSim/pull/80)) | The `money` database; accounts and guarded transfers; purchase holds that return on failure or expiry; opt-in script payouts with a daily limit; fees; staff actions, totals, history and the self-check; region keys; the money service's own certificate and HTTPS port. All of it switched off behind the release switch. |
| Plan 2: the region module, OpenSim fixes and pages ([PR 81](https://github.com/ystudy/GridGate-OpenSim/pull/81), tests in [PR 82](https://github.com/ystudy/GridGate-OpenSim/pull/82)) | `GridGateMoneyModule` for pay, buy, land, passes, payouts and fees; the economy helper for Firestorm's Buy windows, with a strict XML-RPC reader and writer; the Money staff page, the person page and dashboard notices; My coins; the first OpenSim money fixes. |
| Plan 3: visitors and Region Servers ([PR 84](https://github.com/ystudy/GridGate-OpenSim/pull/84)) | Visitor wallets for homes the Gatekeeper recorded; staff can find, read and merge visitor wallets; the ledger runs only where Robust runs; Region Servers pair with a one-time code, and their keys cover only their own regions. |
| Plan 4: Gloebit ([PR 86](https://github.com/ystudy/GridGate-OpenSim/pull/86)) | Gloebit as a mode beside GridGate coins: its settings on the Money page, its DLL and INI only in Gloebit mode, a Region Server running Gloebit with its own app, and no Gloebit secret in the logs. |

### Hardening it (2026-11-15 to 2026-11-19)

These came from the reviews. They are listed by what they make sure of.

| Branch | What it makes sure of |
|---|---|
| Grid info ([PR 87](https://github.com/ystudy/GridGate-OpenSim/pull/87)) | Values that come from another grid are written into OpenSim's INI files as plain text. |
| Debit permission ([PR 88](https://github.com/ystudy/GridGate-OpenSim/pull/88)) | Only an object's owner can let its script spend coins, and a script's answer grants only what that script asked for. |
| Visitor wallet homes ([PR 90](https://github.com/ystudy/GridGate-OpenSim/pull/90)) | A visitor's wallet is reached only through their own home grid's address. |
| Ledger self-check ([PR 91](https://github.com/ystudy/GridGate-OpenSim/pull/91)) | The self-check also checks every entry's running balance and every hold, and the ledger's database user can only add entries. |
| Small fixes ([PR 93](https://github.com/ystudy/GridGate-OpenSim/pull/93)) | Turning money off still lets a purchase already paid finish; a frozen account can still be refunded or taken back from; the mode warning is asked whatever the last mode was; leaving Gloebit restarts a Region Server's regions without it. |
| Test gaps ([PR 94](https://github.com/ystudy/GridGate-OpenSim/pull/94)) | Tests for the cases the review listed, and a request that is too big gets a plain "too large" answer. |
| Verified regions ([PR 98](https://github.com/ystudy/GridGate-OpenSim/pull/98), merges [`45eb44ef`](https://github.com/ystudy/GridGate-OpenSim/commit/45eb44ef), [`0c0e0e99`](https://github.com/ystudy/GridGate-OpenSim/commit/0c0e0e99), [`3c9dffa6`](https://github.com/ystudy/GridGate-OpenSim/commit/3c9dffa6)) | The money service keeps its own record of where each person is; a key charges only people handed to its own regions; regions are pinned to their server; daily limits; alerts; the Regions, Visitors, Limits and Alerts parts of the Money page; Robust records where each session starts; pairing or unpairing a Region Server restarts its regions. |
| Gloebit is the owner's ([`9885a1a1`](https://github.com/ystudy/GridGate-OpenSim/commit/9885a1a1)) | Only the owner turns Gloebit on or saves a Gloebit app. An admin can still turn money off in an emergency. |
| Retries and held fees ([`fa984a90`](https://github.com/ystudy/GridGate-OpenSim/commit/fa984a90)) | A payment keeps one transaction id while it is retried; group join, classified and upload fees are held before the action; land purchases are limited per avatar and one parcel is held at a time; the economy helper limits its lookups. |
| Whole requests ([`1aae0a1f`](https://github.com/ystudy/GridGate-OpenSim/commit/1aae0a1f)) | Every money endpoint reads the whole request before it answers. |
| Where people are ([`089156da`](https://github.com/ystudy/GridGate-OpenSim/commit/089156da)) | A saved permission to spend coins comes back only in script state this program wrote itself; a paired server counts only the logins and handoffs that went to its own address. |
| Re-pointing a Region Server ([`54844561`](https://github.com/ystudy/GridGate-OpenSim/commit/54844561)) | Only the owner points a Region Server at another grid, with their password on that grid; each move is logged; a saved Gloebit app stays with its grid. |
| Group join fees ([`d1828cae`](https://github.com/ystudy/GridGate-OpenSim/commit/d1828cae)) | A group invitation keeps the fee it showed, accepting it never charges more, only the invitee can accept a paid invitation, and nobody pays a join fee twice. |
| Upload fees ([`a0726c31`](https://github.com/ystudy/GridGate-OpenSim/commit/a0726c31)) | Uploads hold the fee before the asset is saved, on both of the viewer's upload paths, and are priced by what is really saved. |
| Pairing, payments and payouts ([`f401e0a8`](https://github.com/ystudy/GridGate-OpenSim/commit/f401e0a8)) | Regions listed when a server pairs wait for the owner to confirm them; a payment whose result can't be found out is treated as not paid; land and passes are checked again around their payment; script payouts run on their own queue with a per-owner rate. |
| The last round ([`72d0f55f`](https://github.com/ystudy/GridGate-OpenSim/commit/72d0f55f)) | A region first seen at a paired server waits for the owner; a script payout is paid from the owner who made the call, only while they still own the object; joins and passes charge at most the lowest price shown; a Region Server's Gloebit app and re-point need the owner's two-factor code; the economy helper reads strict XML-RPC and limits each address; no log prints a secret. |
| Play coins and Gloebit on ([`fd9954be`](https://github.com/ystudy/GridGate-OpenSim/commit/fd9954be)) | The owner's approval: play coins and Gloebit can be turned on. Real coins stay off. |
| Start message ([PR 103](https://github.com/ystudy/GridGate-OpenSim/pull/103)) | The Money page says money starts on the next restart, instead of showing a database error, right after it is turned on. |

## 5. Changes to OpenSim's own code

**Where these fixes live.** They are in GridGate's copy of the OpenSimulator code, in this repository. They have not been sent to, or taken into, the official OpenSimulator project ([opensim/opensim](https://github.com/opensim/opensim)), so a grid running stock OpenSim doesn't have them. The OpenSimulator developers, and anyone else running OpenSim, are welcome to review them and put them into core OpenSim. Each fix is its own small commit, linked below, so it can be read and cherry-picked on its own.

These are small, each in its own commit, marked with a `GridGate:` comment and listed in [`MERGING.md`](https://github.com/ystudy/GridGate-OpenSim/blob/main/MERGING.md), so they survive updates from OpenSimulator. The money module interface (`IMoneyModule`) is unchanged, so other money modules keep working. The README's [Fixes to OpenSim](https://github.com/ystudy/GridGate-OpenSim#fixes-to-opensim) explains the first ones with examples.

**Who may let a script spend coins**

- BUG FIX - `PERMISSION_DEBIT` must come from the object's owner ([`485153a4`](https://github.com/ystudy/GridGate-OpenSim/commit/485153a4)).
- BUG FIX - `auto_grant_all_perms` never grants `PERMISSION_DEBIT` ([`a9db56d3`](https://github.com/ystudy/GridGate-OpenSim/commit/a9db56d3)).
- BUG FIX - only the owner is ever asked for `PERMISSION_DEBIT`, and a script's answer grants only what that script asked for ([`b7ce089f`](https://github.com/ystudy/GridGate-OpenSim/commit/b7ce089f)).
- BUG FIX - a saved `PERMISSION_DEBIT` comes back only in script state this program wrote itself, and old saved state loses it once ([`9015be65`](https://github.com/ystudy/GridGate-OpenSim/commit/9015be65), [`757f6b17`](https://github.com/ystudy/GridGate-OpenSim/commit/757f6b17)).
- BUG FIX - a script payout is paid from the owner who made the call, only while they still own the object and hold the permission ([`7c6b6626`](https://github.com/ystudy/GridGate-OpenSim/commit/7c6b6626)); payouts run on their own queue with a per-owner rate ([`a0f62416`](https://github.com/ystudy/GridGate-OpenSim/commit/a0f62416)).

**`llGiveMoney` and `llTransferLindenDollars`**

- BUG FIX - `llGiveMoney` refuses amounts of 0 or less ([`38441752`](https://github.com/ystudy/GridGate-OpenSim/commit/38441752)).
- BUG FIX - `llGiveMoney` refuses group-owned objects, as `llTransferLindenDollars` already did ([`b908961a`](https://github.com/ystudy/GridGate-OpenSim/commit/b908961a)).
- NEW - `llTransferLindenDollars` can pay visitors from other grids, when the money module can ([`d6f3e6c5`](https://github.com/ystudy/GridGate-OpenSim/commit/d6f3e6c5)).

**Fees**

- BUG FIX - uploads through the older UDP path pay the upload fee ([`5cf5b706`](https://github.com/ystudy/GridGate-OpenSim/commit/5cf5b706)), held before the asset is stored and priced by what is stored ([`09552451`](https://github.com/ystudy/GridGate-OpenSim/commit/09552451), [`cac33247`](https://github.com/ystudy/GridGate-OpenSim/commit/cac33247)); uploads wait for a known fee in every path ([`122032fe`](https://github.com/ystudy/GridGate-OpenSim/commit/122032fe)).
- BUG FIX - classified ads are checked and charged at the grid's fee, not the price the viewer sent ([`9a45df55`](https://github.com/ystudy/GridGate-OpenSim/commit/9a45df55)).
- BUG FIX - group join, invitation, classified and upload fees are held before the action ([`85bebb64`](https://github.com/ystudy/GridGate-OpenSim/commit/85bebb64)); accepting a group invitation charges at most the fee it showed, and a member never pays twice ([`ecb3c75e`](https://github.com/ystudy/GridGate-OpenSim/commit/ecb3c75e), [`f0b45824`](https://github.com/ystudy/GridGate-OpenSim/commit/f0b45824)); a direct join and a parcel pass charge at most the price the viewer was last sent ([`3118babe`](https://github.com/ystudy/GridGate-OpenSim/commit/3118babe)).

**Knowing where people are**

- NEW - Robust records where each session starts ([`76df2c78`](https://github.com/ystudy/GridGate-OpenSim/commit/76df2c78)), and regions raise an event when an avatar crosses into a new region ([`3db7c9e6`](https://github.com/ystudy/GridGate-OpenSim/commit/3db7c9e6)). The money service uses both to know which region may charge whom.

**Config files**

- BUG FIX - values that come from another grid can't expand `${Section|Key}` in OpenSim's INI files ([`f7d9d210`](https://github.com/ystudy/GridGate-OpenSim/commit/f7d9d210)).

## 6. What comes next

- **Real coins** wait for a human security reviewer, then the owner's approval.
- **An automatic "Buy coins" button** (a payment provider's checkout crediting coins on its own) is a later, separate design. Until then staff credit bought coins by hand.
- **The website's Shop and card payments** wait on the real coins review.
- Groups have no wallets in this version.
