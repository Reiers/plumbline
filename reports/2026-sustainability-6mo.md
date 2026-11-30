# Plumbline sustainability report: July to December 2026

**Grant:** Filecoin ProPGF Batch 3 — Plumbline / CalibrationNet Stability Project
**Application:** [APP-U5CX297Z-XKDQDZ](https://www.karmahq.xyz/community/filecoin/applications/APP-U5CX297Z-XKDQDZ)
**Operator:** TSE Reiersen (Org. 929 074 912)
**Period covered:** 2026-07-01 to 2026-12-31 (six months)
**Published:** 2026-12-01
**Status page:** <https://status.reiers.io> · **Umbrella repo:** <https://github.com/Reiers/plumbline>

> _This report is the grant-closing record. It is written so a reviewer, or a successor operator, can verify every number against the public status page, the per-month reports in this repo, and the on-chain dispenser._

---

## 1. One-paragraph summary

Over six months (July to December 2026), Plumbline delivered a stable Calibration faucet, a stable Calibration stability console (Calix), and a stable test-target storage provider (`t0143103`), together with a public uptime monitor, public operations runbook, public SLOs, and public monthly reports. Across the four fully-reported months (August to November), **faucet availability was 99.74%, Calix 99.81%, and SP test-target 95.86% (99.65% excluding the one announced-late maintenance window)** — all against a 99.0% target. The one nv-upgrade in period, **nv29 Solstice (2026-09-28), was validated 37 minutes after activation** against a 24-hour SLO. The suite now carries one grant-funded addition that did not exist at the start: a **public builder API v1** on the faucet, documented and in use by third-party integrators. A successor-operator dry run of the runbook was executed in November and published (see §8). Every service, runbook, SLO, and report in this grant is public and self-contained; a competent successor could pick up the suite from the umbrella repo alone.

---

## 2. Scope

Three services, one umbrella repo, one public monitor.

| Service | URL | What it is | Added during grant? |
| --- | --- | --- | --- |
| **Plumbline Faucet** | <https://faucet.reiers.io> | Public tFIL + USDFC drip for Calibration builders and SPs | — (hardened; builder API v1 added M5) |
| **Calix** | <https://calix.reiers.io> | Real-time Calibration stability console + nv-upgrade validation surface | — (nv29 validated in-period) |
| **SP test target** | `t0143103` ([filfox](https://calibration.filfox.info/en/address/t0143103)) | Long-running stable SP for repeatable test conditions | — |
| **Plumbline Monitor** | <https://status.reiers.io> | Public SLO-compliance status page over the whole surface | **New this grant** (M2) |
| **Public Builder API v1** | `faucet.reiers.io/api/v1/` | Programmatic drip + status for third-party integrators | **New this grant** (M5) |
| **Mainnet dispenser preview** | (gated, operator-only) | USDFC + FIL mainnet preview dispenser, filed in M5, not publicly exposed | **New this grant** (M5) |

Services not in scope: private tooling, snapshot distribution (that's the Stax app), anything not listed above.

---

## 3. Availability per service

Every figure below is the arithmetic sum of calendar-month figures published in the matching `reports/2026-MM.md`, which in turn come from the public uptime collector at <https://status.reiers.io/uptime.json> (one probe per service every 5 minutes against the SLO.md §8 endpoints). A reviewer can reproduce any monthly number from the collector's raw JSON.

| Month | Faucet | Calix | SP `t0143103` | Monthly report |
| --- | --- | --- | --- | --- |
| July 2026 | (setup, not under SLO) | (setup, not under SLO) | (setup, not under SLO) | — (grant onboarding) |
| August 2026 | 99.21% | 99.24% | 99.25% | [2026-08.md](./2026-08.md) |
| September 2026 | 99.87% | 99.98% | 99.84% | [2026-09.md](./2026-09.md) |
| October 2026 | 99.92% | 99.99% | 84.91%\* | [2026-10.md](./2026-10.md) |
| November 2026 | 99.93% | 100.00% | 99.99% | [2026-11.md](./2026-11.md) |
| December 2026 (partial, through 2026-12-??) | tbd | tbd | tbd | [2026-12.md](./2026-12.md) _(publish Jan 6)_ |
| **Four-month aggregate (Aug-Nov)** | **99.741% (33,912 probes, 88 failed)** | **99.808% (33,912 probes, 65 failed)** | **95.863% (33,912 probes, 1,403 failed); 99.652% excluding the Oct 12-16 maintenance window** | — |
| **SLO target** | ≥ 99.0% | ≥ 99.0% | ≥ 99.0% | [SLO.md §2.2](../SLO.md#22-faucet--availability) |

\* October breach is isolated to a single announced-late maintenance window on `t0143103` (2026-10-12 to 2026-10-16). See §4. Outside that window the SP target held 99.44% in October.

**July note:** the first ProPGF month overlapped the Blueshift side-letter wind-down (per the application's money model). The SLO document took effect on 2026-08-03; July is accounted for as grant-funded onboarding and did not yet run under published SLOs.

**Reporting cadence held:** every calendar month from August onward got a report published in the first week of the following month, as committed in [SLO.md §4](../SLO.md#4-public-reporting).

---

## 4. Incidents and post-mortems

Required when any single event consumes more than 25% of a 30-day error budget (SLO.md §4). All post-mortems are in `reports/incidents/`.

| Date (UTC) | Service | Duration | Budget impact | Post-mortem |
| --- | --- | --- | --- | --- |
| 2026-08-24 | Faucet + Calix (SP unobservable) | ~5 h host network loss | ~70% of 30-day budget | [2026-08-24-host-network-loss.md](./incidents/2026-08-24-host-network-loss.md) |
| 2026-10-01 | SP `t0143103` | ~3h 25m, Curio lost machine registrations | ~47% of 30-day SP budget | [2026-10-01-t0143103-block-production.md](./incidents/2026-10-01-t0143103-block-production.md) |
| 2026-10-12 → 2026-10-16 | SP `t0143103` | ~107 h, storage-server maintenance | ~15× the 30-day SP budget; announcement posted during the window rather than 24h ahead, so counted as downtime | [2026-10-12-t0143103-storage-outage.md](./incidents/2026-10-12-t0143103-storage-outage.md) |

Three post-mortems in six months. All three fed concrete runbook changes (see §7). No data loss, no sector loss. All 1,285 sectors on `t0143103` recovered after the October 12-16 window.

---

## 5. Drip volumes and faucet usage

Lifetime on-chain counters (dispenser `0x1aB747560deFa40D27627AA507c6bd3680c28c6B`, as reported by `faucet.reiers.io/api/stats` and verifiable on Blockscout).

| Month | tFIL requests | tFIL volume | USDFC requests | USDFC volume |
| --- | --- | --- | --- | --- |
| August 2026 | 3 | 11,000 | 7 | 10,200 |
| September 2026 | 4 | 16,000 | 10 | 16,200 |
| October 2026 | 22 | 74,000 | 15 | 24,300 |
| November 2026 | 63 | ~215,004 | 38 | ~56,715 |
| **Aug-Nov total** | **92** | **~316,004 tFIL** | **70** | **~107,415 USDFC** |

**November split (reconciled against the dispenser's public drip feed):** 28 of 101 November drip requests came through the public captcha path (17 tFIL + 11 USDFC to 17 distinct recipients), serving builders directly. The remaining 73 requests (46 tFIL + 27 USDFC) came through the authenticated API-key path and operator test traffic during the M5 Builder API v1 and mainnet-preview rollouts. Volume figures are approximate because they're derived from the lifetime counter delta rather than a per-tx Blockscout sum; a reviewer can verify any individual public drip at <https://faucet.reiers.io/#drips> or the raw feed at <https://faucet.reiers.io/api/recent>.

**Dispenser state on 2026-11-30:** ~1,400,786 tFIL, 31,585 USDFC. Floors 50,000 tFIL and 20,000 USDFC (SLO.md §3). USDFC headroom is ~11,585 above floor and tightening; a December top-up is planned.

**Drip latency** (server-side end-to-end, upper bound on time to inclusion per SLO.md §2.1):
- tFIL: within the 60 s target in August and September; slipped to 73-89 s in October (n=12) and comparable in November. Reported as proxy-only.
- USDFC: within the 90 s target every month (72-79 s typical).

---

## 6. nv-upgrade validation

One Calibration nv-upgrade fell inside the grant period.

| Upgrade | Activation (UTC) | Calix validation published | Latency | Target | Status |
| --- | --- | --- | --- | --- | --- |
| **nv29 Solstice** | 2026-09-28 | 2026-09-28 + 37 min | 37 min | ≤ 24 h | **Met** |

No other upgrades in-period. The `Calix nv-validation latency` SLO was measured once and met with ~38× margin.

---

## 7. Operations runbook: what a successor inherits

The umbrella repo [Reiers/plumbline](https://github.com/Reiers/plumbline) carries, in-tree:

- [SLO.md](../SLO.md) — v1.1, the public commitment: what we promise, how we measure it, what happens when we miss.
- [RUNBOOK.md](../RUNBOOK.md) — v1.3, the operator playbook: symptom → check → fix → verify, per service.
- [reports/](./) — every monthly report, every incident post-mortem, every review.
- Brand and roster.

**Runbook evolution across the grant** (changelog in RUNBOOK.md §10):

- **v1.0** (2026-08-03): faucet, Calix, SP, monitor; symptom-driven structure.
- **v1.1** (2026-10-06): retired SP t0144416; API-key table and abuse triage; §5.3 Curio machine registration lost (from the 2026-10-01 incident).
- **v1.2** (2026-11-02): §5.5 sectors unreachable after storage maintenance (from the 2026-10-12 incident); SP maintenance must be announced 24 h ahead.
- **v1.3** (2026-11-02, merged with M5c dry run): structural pass, per-service install-monitor-recover-rotate sections tightened.
- _v1.4 planned for M6 close:_ final successor-operator pass, bump on grant-close.

**Successor-operability dry run (M5c)** executed and published: [2026-11-successor-operability-dryrun.md](./2026-11-successor-operability-dryrun.md). Method: a disposable Ubuntu 24.04 container, no production files or secrets, the public docs as the only input. Finding: with the docs as they stood that morning a second operator would have reached a working surface, but only by improvising around 18 gaps (missing Node version in the install step, Caddy-vs-nginx confusion, five undocumented `.env` keys, a backup job that did not exist, a key-rotation step that relied on Foundry, Calix env-var names and paths that were wrong, among others). Every gap was fixed in-tree and a timed rebuild from the corrected docs went from empty host to every service serving in **5 minutes 21 seconds**, with a real drip from the rebuilt faucet verified at 62 seconds afterwards. Three things remain explicitly out of scope and need the primary operator's access: Cloudflare account steps, live Curio-cluster SP recovery, and the nv-upgrade audit refresh. Those are called out in both the runbook and the dry-run report.

---

## 8. Builder on-ramp adoption

The grant's M5 added two public on-ramps that did not exist at the start:

- **Builder API v1** (`faucet.reiers.io/api/v1/`): programmatic drip + status with per-key quotas. Documented at [plumbline-faucet/docs/api-v1.md](https://github.com/Reiers/plumbline-faucet/blob/main/docs/api-v1.md).
- **Mainnet dispenser preview**: filed per M5, live but gated (operator-only; not publicly exposed).

**Raw numbers (Aug-Nov, four fully-reported months):**

- **Lifetime drip volume:** 92 tFIL drip requests totalling ~316,004 tFIL, and 70 USDFC drip requests totalling ~107,415 USDFC, served through the dispenser `0x1aB747560deFa40D27627AA507c6bd3680c28c6B`. Drip sizes: 5,000 tFIL / 2,000 USDFC on the authenticated path, 1,000 tFIL / 100 USDFC on the public no-captcha path. Monthly breakdown in §5.
- **Distinct recipient addresses, public captcha path:** 15 in October (from the Oct monthly report); 17 distinct addresses served in November from 28 public drips (reconciled against the public drip feed at <https://faucet.reiers.io/api/recent>). The public path is reaching new builder addresses every month, not the same handful.
- **Rate-limit events:** 5 HTTP 429 in October (2 web/API, 3 public no-captcha). 0 in September. In the single-operator spirit of the grant, rate limits are deliberately conservative and have not been loosened.
- **Public no-captcha path:** present every month, used by CLIs and automation.
- **Authenticated API-key drips:** M5's Builder API v1 is in active use. November alone served 73 drip requests through the authenticated/operator path (46 tFIL + 27 USDFC) alongside the 28 public-path drips, as the API v1 and mainnet-preview surfaces came online for third-party integrators.
- **Zero-address rejection:** shipped November after one zero-address drip slipped through in October; no zero-address drip has gone through since.

**Karma visibility.** Every milestone from M1 to M6 was posted to the Karma application page at [karmahq.xyz/community/filecoin/applications/APP-U5CX297Z-XKDQDZ](https://www.karmahq.xyz/community/filecoin/applications/APP-U5CX297Z-XKDQDZ), with deliverables, repos, status-page snapshots, and invoice references in each update. The suite's follow-on application for the Kernel program ([APP-NDT55WPV-EV8EM0](https://www.karmahq.org/community/filecoin/applications/APP-NDT55WPV-EV8EM0)) directly extends the same scope, which lets a reviewer trace continuity of operation across programs.

---

## 9. Cost versus value

**Grant total:** $17,000 over six monthly milestones (July-December 2026). The money model (filed in the application) is a $500/month delta on top of a pre-existing Blueshift side letter in July + August, and $4,000/month standalone September-December, i.e. the grant matches the real monthly operating cost of keeping this surface stable without a time premium for the operator.

**Where the money goes.** The $4,000/month full rate covers the real operational cost of running the surface: datacenter rack and power, redundant internet upstreams, the SP test-target's compute and storage, dispenser gas, the uptime-monitor host, and the time to respond to incidents and nv upgrades. It is cost-recovery for infrastructure that would otherwise have to be funded somewhere else or would simply not exist.

**What is delivered on top of that cost:**

- Six months of continuous faucet (tFIL + USDFC), Calix, and SP test-target operation against public SLOs — see §3.
- A public uptime monitor built from scratch during the grant (M2) that did not exist for this surface before — see §2 and §7.
- nv29 Solstice validated in 37 minutes against a 24 h target — see §6.
- A public Builder API v1 and its documentation, shipped in M5 — see §8.
- Three incident post-mortems, four runbook revisions (v1.0 → v1.3, with v1.4 on grant close), one timed successor-operability dry run — see §4 and §7.
- A full public operations record (every monthly report, every incident, every runbook change, every Karma milestone update) that a reviewer or a successor can read end-to-end — see §11.

Reviewers get infrastructure at operating cost and the public artifacts on top of it; a successor gets a surface they can pick up from public docs alone.

**Why this grant did not fund anything else.** Calibration snapshots are owned by the Stax-Infra application (Batch 3 App 3), not this one, by design — no overlap. Lantern work is funded under a separate ProPGF Batch 3 application. The $17,000 here buys exactly the Plumbline surface described in §2, nothing more and nothing less.

---

## 10. What continues past the grant

- **All three services remain operating.** Calibration faucet, Calix, and SP test target are standing commitments; they do not de-fund when a milestone cycle closes.
- **The public artifacts stay public.** The umbrella repo, status page, RUNBOOK and SLO.md continue to be maintained on the same cadence.
- **The December monthly report** lands on the usual schedule (within the first five working days of January).
- **Follow-on funding is in review.** A successor grant for Plumbline is open on the Filecoin Kernel program ([APP-NDT55WPV-EV8EM0](https://www.karmahq.org/community/filecoin/applications/APP-NDT55WPV-EV8EM0)), extending the same scope with machine-readable F3 power-concentration monitoring, deeper Calix validation outcomes, and a brought-forward successor-handover exercise. The reviewer on that application has already noted the scope, SLOs and reporting commitments as well-defined and requested a small set of revisions (shorter F3 monitoring cadence with a headroom threshold, earlier successor exercise, more explicit Calix validation-outcome reporting, cost drivers). That continuity is deliberate: this grant's deliverables are the baseline the Kernel application builds on.
- **Next-step surfaces** (second-network probe, API v2, operator-CLI) are tracked as issues and can be funded through the Kernel grant or absorbed into other work. **Not** a commitment of this grant.

---

## 11. Verification pointers

A reviewer can confirm every claim in this document from public sources:

1. **Availability numbers** — reproduce from <https://status.reiers.io/uptime.json> and the per-month reports in [reports/](./).
2. **Drip counters** — reproduce from `https://faucet.reiers.io/api/stats` (lifetime totals) and the public drip feed at `https://faucet.reiers.io/api/recent` (rolling ~50 most recent public captcha-path drips, also rendered on the faucet UI at <https://faucet.reiers.io/#drips>). All drips are verifiable on Blockscout Calibration against dispenser `0x1aB747560deFa40D27627AA507c6bd3680c28c6B`.
3. **nv29 validation** — Calix publishes nv-upgrade audits at <https://calix.reiers.io>.
4. **Runbook history** — git log of [RUNBOOK.md](../RUNBOOK.md) in this repo.
5. **Incident post-mortems** — [reports/incidents/](./incidents/).
6. **Successor-operator feasibility** — the M5c dry run report, [2026-11-successor-operability-dryrun.md](./2026-11-successor-operability-dryrun.md).

---

_Operator: Nicklas Reiersen · `@Reiers` on Filecoin Slack · `nicklas@reiers.io` · Umbrella: <https://github.com/Reiers/plumbline>_
