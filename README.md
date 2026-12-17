# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Thu 17 Dec 2026, 1:03:28 PM UAE<br><sub>Thu 17 Dec 2026, 9:03:28 AM UTC</sub> | footer stays at the bottom in Edit | v1.0.88 | [`071db83`](https://github.com/jerrin-v/x-cashflow/commit/071db83cd59baaf859b0cac7573489069affc9d9) |
| Thu 17 Dec 2026, 12:56:34 PM UAE<br><sub>Thu 17 Dec 2026, 8:56:34 AM UTC</sub> | no empty first column in Trash | v1.0.87 | [`c9a9e88`](https://github.com/jerrin-v/x-cashflow/commit/c9a9e88c13075ceddac5a3e61d47cfc6832fe05d) |
| Thu 17 Dec 2026, 12:46:21 PM UAE<br><sub>Thu 17 Dec 2026, 8:46:21 AM UTC</sub> | Edit mode and Undo for deleting, as in X-Jobs v1.3.34 | v1.0.86 | [`3a2ec5e`](https://github.com/jerrin-v/x-cashflow/commit/3a2ec5ed294b7b9ab75ca72b17cd6cb7693ec2ec) |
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
