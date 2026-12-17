# AquaLedger — DoraHacks submission draft

_Prepared 2026-12-09 so submission day is paste-and-check, not writing
under deadline pressure. Fill the three [TODO] links after deployment,
repo publication, and video recording. Target submit ~16 Dec 2026;
hard deadline 18 Dec 2026, 02:00 Africa/Lagos._

## Title

AquaLedger — Community Water Points on Gno.land

## One-line summary

A public, tamper-evident registry of community water points — where
they are, whether they work, and whether the water has been tested —
with an on-chain repair fund, built as a Gno realm.

## Links

- Live deployment (Onyx testnet): https://onyx.testnets.gno.land/r/g16gksq07hkh6eknacx8xl7pfqw0d8ktdl9lku7q/aqualedger
- Public code repository: https://github.com/haardeymola-oss/Aqualedger
- Demo video (≤ ~3 minutes, recorded against the live link): [TODO — video URL]

## Description

Billions of people depend on shared community water points: boreholes,
hand pumps, public taps. When one breaks, there is usually no trusted
record of it — breakdowns and water-quality results live in a paper
logbook that gets lost, or nowhere at all. NGOs drill new boreholes
beside broken ones that only needed a pump handle, and communities keep
drinking from sources that failed their last test because nobody can
prove the result either way.

AquaLedger is the register that fixes this: one shared, append-only
record on Gno.land that no single person can quietly edit, lose, or
deny — usable by any community, NGO, utility, or local government, in
any country.

Designed by a practising WASH Coordinator who inspects community water
points for a living.

### What it does

- **Register** a water point (name, type, community, GPS coordinates).
- **Report breakdowns** (marks the point Broken) and **update status**
  (Working / Needs Repair / Broken) after repairs.
- **Log water-quality test results** — parameter, reading, verdict,
  tester — as a permanent public record.
- **Fund repairs on-chain**: anyone contributes ugnot to a point's
  repair pool, anyone proposes a priced repair, the proposal is marked
  Funded once the pool covers it, and the named repairer completes it
  and is paid from the realm's balance, with the point returning to
  Working.
- **Read it like a web page**: the Render home page leads with status
  counts, a status-mix bar chart, a breakdown queue, and open repair
  proposals; each point has a detail page with its full breakdown,
  test, and repair-fund history. No wallet needed to check whether a
  borehole works.

Every record carries the on-chain address of whoever submitted it, taken
from the transaction itself rather than a typed-in field, so the whole
history is auditable by anyone.

The live registry opens populated with an illustrative demo dataset:
17 water points (16 seeded across 10 countries + 1 registered live in
the demo; 9 Working, 4 Needs Repair, 4 Broken), 9 breakdown reports,
21 water-quality tests (17 passed, 4 failed), 2 priced repair
proposals, and 100,000 ugnot already contributed to a repair fund
during the live demo. Demo names and coordinates are generic, not
real facilities.

### How it is built

A single, commented Gno realm (~900 lines) using the current interrealm
API — `cur realm` crossing functions, caller identity from
`cur.Previous()`, `IsCurrent()` frame checks — with real-coin escrow via
the official `chain/banker` + `unsafe.OriginSend` pattern and
direct-call-only contribution guards. Input is validated throughout,
state is three auditable package-level slices, and pool balances are
computed from the contribution/payout ledger on every read. The unit
suite is 11 tests, all passing, `gno lint`-clean, and the full
contribute → fund → complete repair cycle was verified live under
`gnodev` before testnet deployment.

### Why on-chain

A shared spreadsheet works until it is edited, deleted, or locked in one
person's account. On-chain, the registry is append-only in practice,
owned by nobody and everybody, and free for anyone to read — which is
exactly what a public-health record needs.

## Pre-submit check (delete before pasting)

- [ ] Live link opens the registry (17 points: 16 seeded across
      10 countries + 1 registered live in the demo; 9 Working,
      4 Needs Repair, 4 Broken; 9 reports; 21 tests, 4 failed;
      100,000 ugnot raised).
- [ ] Repo is public, README renders, live + video links filled in.
- [ ] Video plays without login and shows the live URL on screen.
- [ ] No key, mnemonic, or secret anywhere in the repo.
- [ ] Title keeps the distinguishing subtitle (an unrelated EU
      aquaculture project is also called AquaLedger).
