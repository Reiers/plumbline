# Plumbline reports

Public operations record for Plumbline, as committed in [SLO.md §4](../SLO.md#4-public-reporting).

## Grant close-out

| Document | Covers |
| --- | --- |
| [2026-sustainability-6mo.md](./2026-sustainability-6mo.md) | **ProPGF Batch 3 grant-close report — Jul to Dec 2026.** Per-service uptime, drip volumes, nv29 validation, builder on-ramp adoption, cost-vs-value, successor-operability. |

## Monthly operations reports

| Month | Report | Headline |
| --- | --- | --- |
| November 2026 | [2026-11.md](./2026-11.md) | All availability SLOs met. Calix 100%, faucet 99.93%, SP 99.99%. M5 Builder API v1 + mainnet preview shipped. |
| October 2026 | [2026-10.md](./2026-10.md) | Faucet and Calix above target. Planned storage maintenance on the SP test target (Oct 12 to 16); all sectors recovered. |
| September 2026 | [2026-09.md](./2026-09.md) | nv29 Solstice validated 37 min after activation. All availability SLOs met. |
| August 2026 | [2026-08.md](./2026-08.md) | First month under SLO v1.0. All availability SLOs met despite a 5h host network loss. |

## Reviews

| Date | Document |
| --- | --- |
| 2026-11-02 | [Successor-operability dry run: rebuild and recovery from the public docs](./2026-11-successor-operability-dryrun.md) |
| 2026-10-06 | [On-ramp hardening review: faucet + builder API](./2026-10-onramp-hardening-review.md) |

## Incident post-mortems

Required for any single event consuming more than 25% of a 30-day error budget (about 1h 48m against a 99.0% target).

| Date | Post-mortem | Services |
| --- | --- | --- |
| 2026-10-12 | [Planned storage-server maintenance, t0143103](./incidents/2026-10-12-t0143103-storage-outage.md) | SP test target |
| 2026-10-01 | [t0143103 stopped producing blocks](./incidents/2026-10-01-t0143103-block-production.md) | SP test target |
| 2026-08-24 | [Host network loss](./incidents/2026-08-24-host-network-loss.md) | Faucet, Calix (SP unobservable) |

## How the numbers are produced

- **Availability** comes from the uptime collector in [plumbline-monitor](https://github.com/Reiers/plumbline-monitor/tree/main/collector): one probe per service every 5 minutes against the public endpoints listed in SLO.md §8. A month's availability is successful probes divided by total probes. Each failed probe counts as 5 minutes of downtime.
- **Drip latency** is reported as server-side end-to-end time of successful `POST /api/drip/{fil,usdfc}` requests. The faucet responds only after it sees the receipt, so this is an upper bound on the SLI in SLO.md §2.1 (time to inclusion).
- **nv-validation latency** is the time from the Calibration activation epoch to the Calix post-upgrade audit going live.
- Calendar-month figures are reported here. The SLO itself is evaluated over a rolling 30-day window; where that differs materially it is called out.
