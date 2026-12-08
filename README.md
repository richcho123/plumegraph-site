# PlumeGraph

**Parcel-Linked PFAS Liability & Unlisted-Source API** | Ruleset `2026-12-01` | API `v1.2`

Following the August 18, 2026 D.C. Circuit decision upholding CERCLA hazardous-substance designation for PFOA and PFOS, static PDF database radii ($250-$415/site) no longer satisfy institutional acquisition underwriting or All Appropriate Inquiries triage. PlumeGraph resolves each parcel APN against EPA public water service-area polygons (44K+ CWS / 80K+ NCWS), EPA UCMR 5 detections, state PFAS registries, and unlisted industrial NAICS/ECHO emitters into a single normalized `ppt (ng/L)` liability record.

- **Unit Screening Cost:** `$1.00 / parcel` (vs. `$250-$415` static EDR report)
- **Active Jurisdictions:** Federal EPA + CA, MI, NJ, NY, PA (`2026-12-01` ruleset)
- **Delivery Formats:** JSON, CSV, HTML Audit Brief
- **Free 25-Site Pilot Audit:** Email [hello@plumegraph.com](mailto:hello@plumegraph.com) with 25 sample addresses or APNs

## Multi-Jurisdiction Regulatory Normalization Matrix

| Jurisdiction | Analyte Scope | Standard & Status | Normalized Limit (ppt) |
| :--- | :--- | :--- | ---: |
| **Federal EPA** (SDWA + CERCLA) | PFOA, PFOS | Enforceable MCL (Active Final Rule) | 4.0 |
| **Federal EPA** (SDWA Secondary) | PFHxS, PFNA, HFPO-DA; HI | Codified MCL / HI (Proposed Rescission) | 10.0 / HI 1.0 |
| **NJDEP** (New Jersey) | PFOA / PFOS / PFNA | Enforceable MCL & GWQS (+Jun 2026 Soil) | 14 / 13 / 13 |
| **MI EGLE** (Michigan) | PFNA / PFOA / PFOS / PFHxS | Enforceable State MCL (~2,700 PWS) | 6 / 8 / 16 / 51 |
| **NYSDEC** (New York) | PFOA / PFOS | Enforceable State MCL | 10.0 / 10.0 |
| **PADEP** (Pennsylvania) | PFOA / PFOS | Enforceable State MCL | 14.0 / 18.0 |
| **CA SWRCB** (California) | PFOA / PFOS / PFHxS | Advisory NL / RL | NL 4/4/3 · RL 10/40/10 |

## Commercial Terms

- **Pilot Audit — $0 / 25 parcels:** Benchmark PlumeGraph against recent Phase I ESAs or PLL submissions across CA, MI, NJ, NY, PA + national EPA UCMR 5.
- **Growth API — $1.00 / parcel:** Self-serve synchronous batch API (up to 500 parcels per call), full statute & ECHO facility provenance URLs, zero annual minimums.
- **Portfolio Monitor — Custom:** Scheduled re-scoring, change webhooks, and bulk GeoParquet / PostGIS / Snowflake delivery.

**Contact:** [hello@plumegraph.com](mailto:hello@plumegraph.com)
