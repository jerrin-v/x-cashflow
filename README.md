# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 18 Dec 2026, 3:17:22 PM UAE<br><sub>Fri 18 Dec 2026, 11:17:22 AM UTC</sub> | settings fields under their headings | v1.1.1 | [`8e8969a`](https://github.com/jerrin-v/x-cashflow/commit/8e8969ad9784328d059bca96395f43741096a94e) |
| Fri 18 Dec 2026, 3:15:59 PM UAE<br><sub>Fri 18 Dec 2026, 11:15:59 AM UTC</sub> | correct wording when not connected | v1.1.0 | [`614e5aa`](https://github.com/jerrin-v/x-cashflow/commit/614e5aa41c0f5c9fd697d924411158e2a24b0185) |
| Fri 18 Dec 2026, 3:01:19 PM UAE<br><sub>Fri 18 Dec 2026, 11:01:19 AM UTC</sub> | toast text shows again | v1.0.99 | [`5a16c91`](https://github.com/jerrin-v/x-cashflow/commit/5a16c9119a3a2acdfa03de3d0681a7c5cbd3877f) |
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
