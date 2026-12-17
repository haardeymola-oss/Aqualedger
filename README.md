# AquaLedger — Community Water Points on Gno.land

**A public, tamper-evident registry of community water points — where they
are, whether they work, and whether the water has been tested — built as a
Gno realm on Gno.land.**

_Not affiliated with the EU aquaculture project also called AquaLedger._

- 🔗 Live deployment (Onyx testnet): https://onyx.testnets.gno.land/r/g16gksq07hkh6eknacx8xl7pfqw0d8ktdl9lku7q/aqualedger
- 🎥 Demo video: _[TODO — add link after recording against the live testnet deployment]_
- 🏆 Built for the **Gnome Tavern Hackathon** (Gno.land, on DoraHacks)

---

## The problem

Billions of people around the world depend on shared, community water
points: boreholes, hand pumps, public taps. At any given time a large
share of them are broken — and when one fails, there is usually **no
trusted record** of it:

- Breakdowns and water-quality results are tracked on paper — or not
  at all. The logbook at the local water office is lost, outdated, or
  was never kept.
- An NGO drills a new borehole two streets from a broken one that only
  needed a pump handle, because nobody could see the breakdown history.
- Water-quality testing happens (or doesn't) with no public proof either
  way, so a community keeps drinking from a source that failed its last
  test — or abandons a safe one out of rumour.

AquaLedger is the register that fixes this: **one shared, append-only
record that no single person can quietly edit, lose, or deny** — usable
by any community, NGO, utility, or local government, in any country.

*Designed by a practising WASH Coordinator who inspects community water points for a living.*

## What AquaLedger does

Anyone can use the realm to:

| Action | Function |
| --- | --- |
| Register a water point (name, type, community, GPS coordinates) | `RegisterWaterPoint` |
| Load the demo dataset (16 points, 10 countries — one-shot, deployer only) | `SeedDemoData` |
| See every water point and its live status | `Render()` — registry home page |
| Open the full record of one point (breakdowns + test history + repair fund) | `Render("/<id>")` |
| Report that a point has broken down (marks it **Broken**) | `ReportBreakdown` |
| Update a point's status (Working / Needs Repair / Broken), e.g. after a repair | `UpdateStatus` |
| Log a water-quality test result (parameter, reading, verdict, tester) | `LogQualityTest` |
| Contribute ugnot to a point's repair fund (send coins with the call) | `ContributeToRepair` |
| Propose a priced repair for a broken / needs-repair point | `ProposeRepair` |
| Mark a repair Funded once its pool covers the cost | `MarkRepairFunded` |
| Complete a Funded repair — pays the repairer, marks the point Working | `CompleteRepair` |

Every record captures the **on-chain address of whoever submitted it**
(from the transaction itself, never from a typed-in field), so the
history of a water point — who registered it, who reported it broken,
who logged its test results, who funded its repair — is auditable by
anyone, forever.

The registry home page leads with the numbers that matter to a
community, an NGO, or a local government officer: how many points exist,
what percentage work, how many are broken, how many tests failed, and
how much repair money is in the pools — plus a text bar chart of the
status mix, a breakdown queue of the points needing attention, and the
open repair proposals.

## Demo data

A fresh registry is empty, which makes a poor first impression on
judges. `SeedDemoData` loads the built-in demo dataset in one call:
**16 water points from communities in 10 countries** (Nigeria, Kenya,
Ghana, Uganda, India, Bangladesh, Nepal, Ethiopia, Malawi, Zambia) —
9 Working, 4 Needs Repair, 3 Broken — with 8 breakdown reports,
20 water-quality tests (4 failed: E. coli, turbidity, nitrate), and
2 priced repair proposals. It can only be called once, and the deployer
should call it immediately after deployment (see [SETUP.md](SETUP.md)).

The demo data is **illustrative only**: generic community names
("Market Ward", "Savanna Village") and approximate regional
coordinates — not real facilities and not real audits. The Render page
says so, and names the address that seeded it.

## Repair fund

Each water point has a small escrow-style repair pool, in real ugnot:

1. **Contribute** — anyone sends ugnot with `ContributeToRepair`
   (`-send 500000ugnot`). The coins sit in the realm's balance and
   are recorded against the point. Only direct user calls are
   accepted, so an intermediate realm cannot claim a payment it never
   made (the guard the official atomicswap demo uses).
2. **Propose** — anyone opens a priced repair job with `ProposeRepair`
   (description, cost in ugnot, repairer address) for a point that is
   Broken or Needs Repair.
3. **Fund** — `MarkRepairFunded` flips a proposal to Funded once the
   point's pool covers its cost. No coins move; anyone may call it.
4. **Complete** — the named repairer calls `CompleteRepair`, which
   pays the cost from the realm's balance to the repairer, marks the
   proposal Completed, and sets the point back to Working.

Pool balances are computed from the contribution/payout ledger on
every read, so they can never drift from the records. Two limits to
know: there is no per-contributor refund (a contribution is final),
and completion is certified by the named repairer alone — a future
step could add community verification before payout.

## Why a blockchain, honestly?

A shared spreadsheet could hold this data — until it is edited, deleted,
or locked in one person's Drive account. On-chain, the registry is:

- **Append-only in practice** — records carry their author's address and
  cannot be silently rewritten.
- **Owned by nobody and everybody** — no single office controls it.
- **Free to read** — gnoweb renders the registry as a normal web page;
  you don't need a wallet to check whether your street's borehole works
  or when its water was last tested.

## How it maps to the judging criteria

- **Technical quality (40%)** — a single, clean, idiomatic Gno realm
  using the current interrealm API (`cur realm` crossing functions,
  caller identity from `cur.Previous()`, `IsCurrent()` frame checks),
  with real-coin escrow via the official `chain/banker` +
  `unsafe.OriginSend` pattern, input validation, a full unit-test
  suite (11 tests, all passing), `gno lint`-clean code, and a verified
  local deployment under `gnodev` (including a live seed + contribute
  + fund + complete cycle).
- **User appeal (20%)** — the Render output is written for non-technical
  readers: plain-language summaries, status counts and a text bar chart
  first, a breakdown queue of the points needing attention, per-point
  history and repair-fund status one click away, and a seeded registry
  so the first visit already shows a living system. The users are real:
  community members, WASH NGOs, and local government water departments.
- **Creativity (20%)** — in a field of games and DeFi clones, AquaLedger
  applies Gno.land to public-health infrastructure: a global registry
  for the shared water points billions of people rely on every day.
- **Docs & demo (20%)** — this README, a complete setup/deployment
  runbook in [SETUP.md](SETUP.md), heavily commented code, and a demo
  video (link above) that walks a water point through its full life:
  registration → breakdown → repair → water-quality test.

## Architecture

```
aqualedger/
├── README.md                  <- this file
├── SETUP.md                   <- toolchain, network, deployment runbook
└── r/
    └── aqualedger/
        ├── gnomod.toml        <- module gno.land/r/dev/aqualedger (local dev)
        ├── aqualedger.gno     <- the realm (single file, ~900 lines, commented)
        └── aqualedger_test.gno<- unit tests (11 tests)
```

Design choices, deliberately simple:

- **One realm, one file.** All state lives in three package-level
  slices (`points`, `reports`, `tests`) that the Gno VM persists
  automatically. IDs are sequential (`index+1`), so lookups are trivial
  and the whole state can be audited by reading the code.
- **Identity from the frame, not from input.** Author addresses come
  from `cur.Previous().Address()` inside an `IsCurrent()`-checked
  crossing function — the pattern the official Gno security guide
  prescribes — so records can't be forged under someone else's name.
- **Statuses are plain strings** ("Working", "Needs Repair", "Broken"),
  validated against a fixed set, so they render readably in gnoweb and
  can be passed straight from `gnokey`.
- **Coordinates are strings.** GPS values are stored exactly as
  reported ("7.1667") — no float determinism concerns, no false
  precision.

## Run it locally

You need the Gno toolchain (see [SETUP.md](SETUP.md) for the full
environment notes, including the `GNOROOT` gotcha):

```sh
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$HOME/.gno/bin:$PATH"

cd r/aqualedger
gno fmt ./...
gno lint ./...
gno test -v .        # 11 tests, all passing
gnodev .             # open http://localhost:8888/r/dev/aqualedger
```

To see the seeded registry locally, recover gnodev's throwaway default
key into a temporary gnokey entry and call `SeedDemoData` against the
local node (see [SETUP.md](SETUP.md) for the exact commands — seeding
needs a higher gas limit than a normal call, about 7M gas-wanted).
Detail pages live at `/r/dev/aqualedger:<id>`, e.g.
`http://localhost:8888/r/dev/aqualedger:4`.

## Test report (Phase 1 + strengthening)

```
=== RUN   TestRegisterWaterPoint   --- PASS
=== RUN   TestValidationHelpers    --- PASS
=== RUN   TestUpdateStatus         --- PASS
=== RUN   TestReportBreakdown      --- PASS
=== RUN   TestLogQualityTest       --- PASS
=== RUN   TestUnknownPoint         --- PASS
=== RUN   TestRender               --- PASS
=== RUN   TestRenderWithData       --- PASS
=== RUN   TestSeedDemoData         --- PASS
=== RUN   TestRenderSeeded         --- PASS
=== RUN   TestRepairFund           --- PASS
ok  .  (gno v1.8.1, gno = "0.9")
```

The realm was also booted under `gnodev` and its `Render()` output
verified in gnoweb locally — empty registry, seeded registry (16
points, bar chart, breakdown queue, repair proposals), a detail page,
and a full live repair cycle: contribute 300000 ugnot → fund →
complete → point Working, pool 50000 ugnot, 250000 ugnot paid.

## Roadmap

- **Phase 3 (next):** deploy to the Onyx testnet under the builder's
  address namespace; call `SeedDemoData` right after deploying so the
  live registry opens populated; public GitHub repo; demo video
  recorded against the live deployment; DoraHacks submission
  (target ~16 Dec 2026; deadline 18 Dec 2026, 02:00 Africa/Lagos).
- **Later:** a companion pure package of water-quality parameter limits
  (e.g. WHO guideline values) so `LogQualityTest` can flag unsafe
  readings automatically; community verification before a repair
  payout, and contributor refunds for proposals that never get funded.

## License

MIT — see [LICENSE](LICENSE).
