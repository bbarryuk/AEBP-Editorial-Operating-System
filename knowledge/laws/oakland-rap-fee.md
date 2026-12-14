---
title: Oakland Rent Program Service Fee (RAP Fee) — Amount, Deadlines, Late Charges, Tenant Pass-Through
doc_type: informative
owner: Brian
last_verified: 2026-12-13
next_review: 2027-07-01 (when the FY 2027-28 Master Fee Schedule takes effect; re-check the per-unit amount)
review_frequency: annual
authority: Local Ordinance (OMC 8.22.500) + adopted Master Fee Schedule (amount)
confidence: Level 1 — fee amount read from the City's FY 2026-27 adopted Master Fee Schedule (p. N-1), supplied by Brian 2026-12-13; rules read from OMC 8.22.500 and confirmed against live code text 2026-12-13
review_method: Manual — Master Fee Schedule text supplied by Brian; OMC 8.22.500 fetched from a live code mirror and compared with the repo snapshot
source:
  - https://www.oaklandca.gov/Government/Finance-Budget/Financial-Reporting/City-of-Oakland-Master-Fee-Schedules
  - https://www.oaklandca.gov/Community/Housing-Programs-Support/Rent-Adjustment-Program-RAP/Rent-Adjustment-Program-Fee-and-Exemptions
  - https://www.oaklandca.gov/Community/Housing-Programs-Support/Rent-Adjustment-Program-RAP/For-Property-Owners/Pay-Rent-Adjustment-Program-Fee-Business-Taxes
source_text:  # verbatim snapshots in knowledge/sources/ — verify against the live source before publishing (EVD-SOURCE-SNAPSHOTS)
  - knowledge/sources/local/oakland/oakland-mfs-fy2026-27-rent-adjustment.txt
  - knowledge/sources/local/oakland/omc-8.22-art4-rent-program-fee.txt
  - knowledge/sources/local/oakland/omc-8.22-art1-rent-adjustment.txt
---

# Oakland Rent Program Service Fee (RAP Fee)

Built 2026-12-13 for the Dec 14, 2026 cornerstone ("East Bay Landlord Year-End Checklist for 2027," dev post 10623). The City's web pages gave $137 per unit "as of 7/1/2025" with no fiscal year, so the 2027 amount couldn't be confirmed until Brian supplied the FY 2026-27 Master Fee Schedule. Cite this file for the RAP fee instead of the City's undated web pages.

## FY 2026-27 figures (Master Fee Schedule, effective July 1, 2026, p. N-1)

| Item | Amount |
|---|---|
| Annual Rent Program Service Fee | **$137.00 per unit** (due January 1, delinquent March 1) |
| Paid within 30 days late | $137.00 + 10% |
| Paid within 60 days late | $137.00 + 25% |
| Paid more than 60 days late | $137.00 + 50%, plus simple interest of 1% per month or fraction of a month on fee + late charges |
| Tenant share when paid on time (50%) | $68.50 per unit (AEBP arithmetic) |
| Ellis Act application fee (withdraw unit from rental market) | $262.50 per unit |

The amount is unchanged from FY 2025-26 ($137, per the City's "as of 7/1/2025" page). **Re-check each July:** the City Council sets the amount in the Master Fee Schedule (OMC 8.22.500 C), so it can change every fiscal year.

## Rules (OMC 8.22.500, unchanged since Ord. 13695, 2022)

- **Due January 1, delinquent if not paid by March 1** (8.22.500 F). Paid to the Business Tax Office, not RAP.
- **Pass-through (8.22.500 G):** for RAP-covered units, the owner may pass through half the fee to the tenant "in the year in which it is due, unless the owner does not pay the fee before the date it is deemed delinquent." Penalties, delinquent charges and interest can never be passed through. Units subject to the fee but not covered by RAP (just-cause-only) are "not subject to the limitation in this Subsection."
- **Not a rent increase (8.22.070 G):** the pass-through "shall not be added to the rent to calculate the CPI Rent Adjustment or any other rent adjustment and shall not be considered a rent increase."
- **Delinquent owner (8.22.500 H):** can't respond to a tenant petition or petition for a rent increase until the fee and charges are paid.
- **Late charges and collection (8.22.500 I):** 10% / 25% / 50% tiers, 1% simple interest per month, and after fiscal year-end the City's collection costs including attorney's fees.
- **Not stated anywhere we've checked:** a required notice form or timing for billing the tenant half. The City's 2019 rental housing guide says owners and tenants "may come to an agreement to prorate the tenants' portion monthly." Don't claim a notice requirement without a source.
- **Separate from registration:** the annual Rent Registry update (OMC 8.22.510, due March 1) is a separate obligation filed with RAP, not the Business Tax Office. See `local-rent-registry-manager-change.md`.

## AEBP practice

See `knowledge/company/anecdote-log.md`, entries 2026-11-29 and 2026-12-13. In short: AEBP pays the fee for most Oakland clients. AEBP sends all owners an annual reminder, and most ask AEBP to pay it for them. For owners who pay it themselves, AEBP charges the tenant half only after the owner confirms the fee is paid; it is not charged automatically.

## Used in

Dev post 10623 and video page 10624 (Dec 14, 2026 cornerstone). Planned: Dec 17, 2026 Thursday Tip (RAP fee tenant half).
