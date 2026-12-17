# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Thu 17 Dec 2026, 12:46:21 PM UAE<br><sub>Thu 17 Dec 2026, 8:46:21 AM UTC</sub> | Edit mode and Undo for deleting, as in X-Jobs v1.3.34 | v1.0.86 | [`3a2ec5e`](https://github.com/jerrin-v/x-cashflow/commit/3a2ec5ed294b7b9ab75ca72b17cd6cb7693ec2ec) |
| Thu 17 Dec 2026, 12:23:58 PM UAE<br><sub>Thu 17 Dec 2026, 8:23:58 AM UTC</sub> | tighter Budget stage rows on phones | v1.0.85 | [`6687cc4`](https://github.com/jerrin-v/x-cashflow/commit/6687cc4314408881963d25c9e5db3cae69a87128) |
| Thu 17 Dec 2026, 12:21:18 PM UAE<br><sub>Thu 17 Dec 2026, 8:21:18 AM UTC</sub> | drag to scroll sideways with a mouse | v1.0.84 | [`0fea98b`](https://github.com/jerrin-v/x-cashflow/commit/0fea98b5747ea929509c2f0e6dd26f20933d092c) |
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
