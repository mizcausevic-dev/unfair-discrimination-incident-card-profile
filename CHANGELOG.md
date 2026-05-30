# Changelog

## [0.1] — 2026-05-29

### Added

- Initial profile (`profile.json`).
- 10-event-type taxonomy covering ai-unfair-discrimination-pattern + ai-individual-adverse-action-error + ai-ecdis-input-defect + ai-fcra-dispute-pattern + ai-actuarial-soundness-defect + ai-third-party-vendor-control-failure + ai-governance-program-gap + ai-consumer-notice-defect + ai-data-breach-with-ai-component + ai-state-doi-exam-finding.
- 4-tier severity scale (S1-low / S2-moderate / S3-serious / S4-critical) with explicit regulator-notification triggers.
- 6 regulator-referral pathways with evaluation-state tracking (filed / scheduled / evaluated-not-applicable / evaluated-not-required + reasons).
- Required + recommended field lists.
- Audit-stream emission conventions (`unfair_discrimination_incident.filed` / `.remediated` / `.regulator_referred`).
- Canonical example: Coastguard Insurance S3-serious unfair-discrimination pattern (VendorI ClaimsTriage v3.x AIAN rural property four-fifths violation, 47 consumers across CT/NH/VT/RI), with full regulator-referral evaluation chain.

### Not yet

- Per-event-type specific field requirements (e.g. FCRA-specific fields for ai-fcra-dispute-pattern).
- Cross-vertical Incident Card harmonization (planned future Suite-level work).
