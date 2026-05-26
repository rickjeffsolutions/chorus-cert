# CHANGELOG

All notable changes to ChorusCert are documented here.

---

## [2.4.1] – 2026-04-03

- Hotfix for CCLI license tier misclassification that was flagging Tier 3 congregations as Tier 1 during the Sunday morning sync window — this was causing false positives for about 12% of users on the Planning Center integration (#1337)
- Fixed a race condition in the ProPresenter webhook handler that would occasionally swallow setlist submissions silently
- Minor fixes

---

## [2.4.0] – 2026-02-18

- Added real-time BMI streaming license cross-reference; previously BMI coverage checks were batched nightly which was way too slow if someone added a song day-of (#892)
- EasyWorship plugin now supports v7.4+ — the old adapter was using a deprecated COM interface and honestly I'm surprised it worked as long as it did
- Overhauled the mobile setlist submission flow so song leaders can flag a song as "pending approval" instead of the app just blocking them outright; worship teams were getting frustrated when a song was in legal gray territory fifteen minutes before service
- Performance improvements

---

## [2.3.2] – 2025-11-07

- Patched SESAC catalog lookup to handle the October metadata schema change on their end — song matches were silently falling back to title-only matching for about three weeks before I caught it (#441)
- Improved duplicate detection when the same song appears under multiple publishers across CCLI and BMI; edge case but it was generating phantom violation warnings for a handful of hymn arrangements

---

## [2.3.0] – 2025-08-14

- Initial Planning Center OAuth 2.0 migration; the old API key flow is still supported but deprecated and I'll probably kill it in 2.5
- Added per-service violation summary report that worship administrators can export as PDF — most of the requests for this came from churches that were already in the middle of an audit and needed documentation fast
- Rewrote the license tier ingestion pipeline from scratch; the old version had accrued enough special-case logic for edge-case CCLI reporting categories that it was basically unmaintainable
- Minor fixes