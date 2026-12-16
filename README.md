# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 16 Dec 2026, 2:46:23 PM UAE<br><sub>Wed 16 Dec 2026, 10:46:23 AM UTC</sub> | one hero card padding on every page | v1.0.74 | [`0548341`](https://github.com/jerrin-v/x-cashflow/commit/054834157e2e946b29c3ed6d32fd24219e5fe8a9) |
| Wed 16 Dec 2026, 1:21:03 PM UAE<br><sub>Wed 16 Dec 2026, 9:21:03 AM UTC</sub> | one Edit on the payment page | v1.0.73 | [`b0c4333`](https://github.com/jerrin-v/x-cashflow/commit/b0c433394d1280cdf1ea9e0f094e49fd87f36893) |
| Wed 16 Dec 2026, 1:10:25 PM UAE<br><sub>Wed 16 Dec 2026, 9:10:25 AM UTC</sub> | view switch at the right end; round trash button on phones | v1.0.72 | [`f9d4365`](https://github.com/jerrin-v/x-cashflow/commit/f9d43655c242e83afae81ff34171ac27f604b9d1) |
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
