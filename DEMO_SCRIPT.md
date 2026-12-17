# AquaLedger — Demo Video Script & Shot List

**Target length:** 2–3 minutes (aim ~2:30). **Format:** screen recording of
the live registry, with voiceover narration. No face-to-camera needed, but
the voiceover should be the builder's own voice.

> ⚠️ **IMPORTANT — final video rule:** the FINAL video must be recorded
> against the **LIVE testnet deployment**
> (`https://onyx.testnets.gno.land/r/<g1-address>/aqualedger`), NOT against
> local `gnodev`. A local recording is only a **rehearsal draft** — use it
> to practise timing and narration, then re-record the same shots on the
> live link once Phase 3 deployment is done.

## Structure & narration

### 0:00–0:20 — The problem (problem-first, no code on screen yet)

**On screen:** Title card — "AquaLedger — Community Water Points on
Gno.land" (plain text card or the README header). Optionally a still of
the seeded registry's stats bar.

**Narration:**

> "Billions of people around the world depend on shared water points —
> boreholes, hand pumps, public taps. But at any given time, a large share
> of them are broken — and when one fails, there's usually no trusted
> record of it. Breakdowns and water-quality results are tracked on
> paper — or not at all."

**Caption:** "Billions rely on shared water points. Most breakdowns are
never recorded."

### 0:20–1:00 — The registry walkthrough

**On screen:** Live registry home page. Scroll slowly through: stats +
text bar chart, breakdown queue, point list. Then click into one point's
detail page — show its breakdown history, then scroll to a **failed**
water-quality test (E. coli / turbidity).

**Narration:**

> "AquaLedger is a public, tamper-evident registry on Gno.land. Here you
> can see every registered water point, whether it works, and what's
> broken. This is the breakdown queue — the points needing attention
> first. And here is one point's full history: when it broke, and its
> water-quality tests — including this one, which failed for E. coli.
> Every record is on-chain, with the address of whoever submitted it,
> so nobody can quietly rewrite it."

**Captions:** "Live registry — 16 points, 10 countries" · "Breakdown
queue" · "Failed test: E. coli"

**Shots:**
1. Home page top — stats + bar chart (hold ~5 s).
2. Scroll to breakdown queue — point at the first Broken entry.
3. Click detail page of a Broken point (e.g. point 4) — show breakdown
   history.
4. Scroll to quality tests — highlight a failed result.

### 1:00–1:45 — The repair fund flow

**On screen:** The same point's repair-fund section. Show, in order:
contribute (the transaction being sent — record the terminal/`gnokey`
call, or the pool balance before/after), the open repair proposal,
marking it Funded, then completing it — ending on the point showing
**Working** with the updated pool balance.

> If the live repair cycle is awkward to film in one take, film the
> balance **before** and **after** as two shots and narrate across the
> cut. The seeded proposal #1 (cost 250,000 ugnot) is the one to use —
> see SETUP.md §7 for the exact commands. Do the repair-fund demo on a
> **fresh seeded point first**, or accept that the live registry will
> show this repair as already completed — either is fine, say so in
> narration if needed.

**Narration:**

> "And when a point breaks, the community can fix it — on-chain. Anyone
> can contribute to the point's repair fund. A repairer proposes a priced
> repair. Once the pool covers the cost, it's marked funded — and when
> the repair is done, the repairer is paid from the pool, automatically,
> and the point is Working again. No office, no paperwork, no lost
> money."

**Captions:** "Contribute → Propose → Fund → Complete" · "Point is
Working again"

**Shots:**
5. Repair-fund section — pool balance before.
6. Terminal: `ContributeToRepair` call (or the updated balance after).
7. Proposal list — proposal #1, Funded.
8. Point detail after completion — status Working, pool 50,000 ugnot.

### 1:45–2:30 — Why on-chain, and the close

**On screen:** Back to the home page (stats). End card with the live
link and the repo link.

**Narration:**

> "Why a blockchain? A spreadsheet can be edited, deleted, or locked in
> one person's account. This record is append-only, owned by nobody and
> everybody, and free for anyone to read — no wallet needed. It works
> for any community, NGO, or utility, in any country. AquaLedger —
> community water points on Gno.land."

**Captions:** "Append-only · Public · Free to read" · live link URL.

**Shots:**
9. Home page, slow scroll up to stats.
10. End card: live link + GitHub repo link.

## Shot list — URLs to capture

| # | Shot | Local rehearsal URL (gnodev) | Live URL (swap in after deployment) |
| --- | --- | --- | --- |
| 1–2 | Home page: stats, bar chart, breakdown queue | `http://localhost:8888/r/dev/aqualedger` | `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger` |
| 3–4 | Detail page: history + failed test | `http://localhost:8888/r/dev/aqualedger:4` | `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger:4` |
| 5–8 | Repair fund: pool, proposal, completion | same detail page as above | same detail page as above |
| 9–10 | Home page + end card | `http://localhost:8888/r/dev/aqualedger` | `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger` |

Replace `<g1-address>` with the deployer's actual address in every live
URL. The seeded demo data (16 points, 10 countries) is what makes the
registry look alive — **seed before recording**.

## Recording checklist

- [ ] Record in 1080p, browser zoomed to 100%, clean browser (no
      bookmarks bar, no extra tabs).
- [ ] Seed the registry first (`SeedDemoData` — one-shot; see SETUP.md).
- [ ] Practise the narration once over the rehearsal recording; keep the
      final under 3 minutes.
- [ ] Speak slowly and clearly; pause between sections.
- [ ] Upload the final video (unlisted YouTube link is fine) and paste
      the link into README.md, replacing the `[TODO]` placeholder.
- [ ] Add the same link to the DoraHacks submission.
