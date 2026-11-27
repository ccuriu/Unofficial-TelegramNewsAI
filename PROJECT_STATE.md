# Unofficial TelegramNewsAI — Project State

Updated: 2026-11-27

## Supported baseline

- Public release: `v5.5.0 Stable` (2026-09-25).
- Export schema 8; digest profile 9.1; maximum 50 selected sources.
- Production transport: Telethon / MTProto, sequential collection.
- Main source branch: `main`. The published release tag is immutable; subsequent documentation, fixture and standalone updater fixes are recorded in Git history.
- Last verified pre-cleanup main CI: [successful Windows run](https://github.com/ccuriu/Unofficial-TelegramNewsAI/actions/runs/42422698052).

## Accepted evidence

- Real 50-source acceptance: no observed FloodWait, forced reauthorization, session/account safety signal or message-loss regression; SQLite quick_check OK. This is not a guarantee from Telegram.
- Offline regressions cover search, retention, event candidates, continuity, source links and JSON/Markdown export.
- Windows launcher, clean install, standalone updater and in-place update acceptance passed; live update preserved session, credentials, settings, channels and database byte-for-byte.
- Public ZIP, checksum, standalone updater and quick-start PDF are available in the [release](https://github.com/ccuriu/Unofficial-TelegramNewsAI/releases/tag/v5.5.0).

## Current phase: stable maintenance

The supported product flow is complete: selected Telegram sources → local SQLite history → search/period selection → Markdown/JSON export → optional user-initiated external analysis. No embedded AI API or automatic external AI transfer.

Prefer reproducible bug fixes, security maintenance and demonstrated usability improvements. Do not reopen transport development, increase source limits or add aggressive parallelism merely to extend the feature list. Keep Ukrainian, Russian and English language-processing coverage and synthetic test fixtures.

The Web-preview experiment was not accepted as a production replacement: 764 of 798 reference IDs represented (95.7%), 34 unexplained omissions. Keep Telethon; do not add an automatic fallback without equivalent completeness and a new review of platform conditions.

## Historical research

Completed test and research records remain available at the audited historical revision, rather than as active documentation:

- [Telegram API acceptance](https://github.com/ccuriu/Unofficial-TelegramNewsAI/blob/d387c0cef41116711b17aa02ed7fa9d22c4ae53e/docs/TELEGRAM_API_TESTING.md)
- [Web-preview experiment](https://github.com/ccuriu/Unofficial-TelegramNewsAI/blob/d387c0cef41116711b17aa02ed7fa9d22c4ae53e/docs/WEB_PREVIEW_EXPERIMENT.md)
- [September 2026 platform research](https://github.com/ccuriu/Unofficial-TelegramNewsAI/blob/d387c0cef41116711b17aa02ed7fa9d22c4ae53e/docs/TELEGRAM_API_TERMS_RESEARCH_2026-09-22.md) — historical only; it is not a current compliance conclusion.

## Safety and next action

See [SECURITY.md](SECURITY.md) for current product safety and privacy rules. Protect user credentials, session, database, settings, channel list, logs and exports. Keep release and updater allowlists. Stop the network stage on FloodWait or account/session safety signals.

Next action: maintain the Stable line; investigate reproducible reports or dependency/security changes when they arise. No new product development stage is required solely because time has passed.
