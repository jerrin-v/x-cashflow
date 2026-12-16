# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 16 Dec 2026, 1:04:00 PM UAE<br><sub>Wed 16 Dec 2026, 9:04:00 AM UTC</sub> | tick box outline as X-Jobs | v1.0.71 | [`92a6cbc`](https://github.com/jerrin-v/x-cashflow/commit/92a6cbc37bde74d6e39b184ca8ca2aa117784c6f) |
| Wed 16 Dec 2026, 12:52:14 PM UAE<br><sub>Wed 16 Dec 2026, 8:52:14 AM UTC</sub> | X-Jobs tick boxes, one Trash button, Move to Trash dialog spacing | v1.0.70 | [`71b74c1`](https://github.com/jerrin-v/x-cashflow/commit/71b74c176fa2eae462bdce38d90a5a4eb9b4e94c) |
| Wed 16 Dec 2026, 12:36:46 PM UAE<br><sub>Wed 16 Dec 2026, 8:36:46 AM UTC</sub> | Trash replaces Archive; delete asks why, then permanent delete or empty trash | v1.0.69 | [`302c280`](https://github.com/jerrin-v/x-cashflow/commit/302c28032f69d1a4bf5f757b944f1e90acd1a4e5) |
<!-- latest-updates:end -->

## Open it

1. **Open the website** above in Chrome, Edge, Firefox or Safari and sign in.
2. **Add a payment** the moment you pay, with the bill's photo or PDF.
3. **Watch the budget**: the gauge and the stage bars say what is left before you commit.

## Update it

1. **Ask Claude for the change.** The version goes up by 1 in the last place (v1.1.0 → v1.1.1 → …).
2. **Say "Push".** Nothing is pushed here before that.
3. The update shows in the table above, and on the website a minute or two later.

## What's in this repo

- `backup/` — the app, sealed with [age](https://age-encryption.org), and the version it holds.
- `keys/backup-recipient.txt` — the public key the backup is sealed with.
- `tools/` — seals a new version and keeps the table above up to date.
- `.github/workflows/` — publish the website and update the table after every push.

**If the website is ever gone, see [RESTORE.md](RESTORE.md).**

Note: the payments, bills and settings live in the owner's own database, not in this repo.

---

© 2026 Jerrin Varghese. All rights reserved — see [LICENSE](LICENSE).
