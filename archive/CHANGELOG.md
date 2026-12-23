# Changelog

## Unreleased - 2026-12-23

- Corrected the optional people-data query staging to prevent Power Query's
	Formula Firewall from blocking refresh under standard privacy isolation.
- Preserved all report pages, visuals, measures, relationships, formatting,
	bookmarks, navigation, and existing source behavior.

## Unreleased - 2026-11-23

- Updated the canonical template to support both `cowork*` and
	`PersonCoworkActivityMetrics*` usage export names.
- Made the `people*` / `PeopleMetaData*` organizational file optional. When it
	is absent, the report retains usage IDs and uses safe organizational defaults.
- Made `Organization`, `Function` / `FunctionType`, and `IsCopilotLicensed`
	optional while continuing to require `PeopleHistoricalId` when a people file
	is supplied.
- Preserved all report pages, visuals, measures, relationships, formatting,
	bookmarks, navigation, and existing selector behavior.
- Validated exact package preservation, strict metadata parsing, an acyclic
	query graph, and 47 fabricated native Power Query assertions.

## Unreleased - 2026-10-28

- Replaced the canonical template with the supplied `Cowork Super User V1.pbit`
	and the canonical demonstration report with `CoworkSuperUser- DEMO.pbix`,
	preserving both binaries byte-for-byte.
- Copied the reference README, setup guide, walkthrough, interpretation deck,
	Overview preview, and synthetic CSVs from `llorenz28/CoworkSuperUsage` commit
	`58702fd48cbd0983b4bcb7390f1a4b8d45ebce11`.
- Adapted documentation links to the existing Microsoft download filenames and
	retained the reference content's MIT attribution.
- Updated release hashes and verified the sample CSV contract. Earlier Desktop,
	model-metadata, and package-privacy checks do not certify the replacement
	Power BI files; those checks remain pending.

## 2026-10-27

- Replaced the public release binaries with the Cowork Super User V1 template,
	synthetic PBIX, interpretation guide, and natural-voice walkthrough.
- Consolidated the two obsolete connection-edition downloads into one
	`CoworkSuperUser.pbit` template.
- Updated the public documentation for the eight-page report, two-CSV input
	contract, 35 priority glossary metrics, modeled-value boundaries, and Public
	classification.
- Replaced the retired saved-query setup with the Consumption Dashboard >
	Explore Cowork > Export data workflow, including global-access, delegation,
	license, data-freshness, and export-privacy guidance.
- Confirmed that the PBIX contains only generated synthetic data and that the
	PBIT has an unset source parameter with no imported model cache.
- Removed the previous report's transcript and subtitle files because they do
	not match the replacement walkthrough.
- Removed the previous walkthrough's build scripts and timeline because they
	regenerated the retired report rather than the replacement MP4.

## 1.0.1 - 2026-09-25

- Documented all 117 current semantic-model measures, including hidden helpers and bookmark-only report states.
- Removed stale glossary entries and legacy Novice terminology in favor of Developing.
- Reworked the Methods and Metric Guide into a readable four-column layout.
- Enforced the complete Person Query field contract and exact `Service Name = "Cowork"` consumption filter.
- Replaced the fixed six-month request with all available Cowork history from the first available week, targeting at least 12 covered weeks when available.
- Added the inline narrated walkthrough and reorganized the public README around quick start, connection paths, query setup, release assets, security, and interpretation.
- Re-exported both data-free PBIT connection editions and refreshed the interpretation storyboard.

## 2026-09-24

- Added optimized-export and Direct Query PBIT variants with the same report experience.
- Added both connection options to Start Here.
- Preserved available-history behavior for customer datasets shorter than 12 weeks.
- Aligned every page header to its content grid.
- Added sanitized PBIP source, setup guidance, validation tooling, and release hashes.
- Published root-level template downloads.
- Added a 24-slide interpretation storyboard and detailed interpretation guide.
- Added a 1080p narrated walkthrough, transcript, captions, timeline, and reproducible media build.
- Added deterministic fabricated dashboard screenshots and animated preview.
- Added full Person Query and Cowork consumption query instructions, troubleshooting, RLS, publishing, and admin-email guidance.
- Added Analytics Hub discovery links and related Microsoft resources.
