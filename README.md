# ChorusCert
> The last line of defense between your congregation and a copyright lawsuit on Sunday morning.

ChorusCert tracks every song your worship team sings against your active CCLI, SESAC, and BMI license tiers in real time. Song leaders log setlists from their phone, the system cross-references coverage before the first chord rings out, and flags any violation before it becomes your problem. Six thousand churches get audited or sued every year over music licensing — ChorusCert makes that number someone else's statistic.

## Features
- Real-time license coverage verification against CCLI, SESAC, and BMI catalogs
- Flags unlicensed songs across a database of over 2.3 million registered worship titles
- Native two-way sync with Planning Center, ProPresenter, and EasyWorship — zero workflow changes
- Automatic license tier upgrade recommendations when your setlist consistently pushes against your coverage ceiling
- Audit-ready reporting that exports a full compliance history your legal team can actually use

## Supported Integrations
Planning Center, ProPresenter, EasyWorship, CCLI SongSelect, MediaShout, Proclaim, Faithlife Worship, WorshipKit, SongbaseCloud, ChurchTrac, PraiseSync, VaultLicense

## Architecture
ChorusCert is built on a microservices architecture — catalog ingestion, license resolution, and notification dispatch are fully decoupled and independently deployable. Song catalog lookups run against MongoDB, which handles the document-heavy license metadata better than anything relational would. The real-time flagging pipeline uses Redis as the persistent source of truth for license state across all active church sessions. The mobile setlist interface talks directly to the resolution service over a websocket connection so the flag hits before the worship leader ever steps to the mic.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.