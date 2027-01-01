# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 01 Jan 2027, 8:55:04 PM UAE<br><sub>Fri 01 Jan 2027, 4:55:04 PM UTC</sub> | profile details stay saved after a refresh, Settings opens at the top | v1.1.43 | [`0080311`](https://github.com/jerrin-v/x-cashflow/commit/008031129eeb3a2bd3b661f421de5f6010442c0a) |
| Fri 01 Jan 2027, 8:06:07 PM UAE<br><sub>Fri 01 Jan 2027, 4:06:07 PM UTC</sub> | full backup includes the profile picture | v1.1.42 | [`d7b83be`](https://github.com/jerrin-v/x-cashflow/commit/d7b83bee9420fe9f44b2ad5e2468e2f2ceb8e763) |
| Tue 29 Dec 2026, 5:40:31 PM UAE<br><sub>Tue 29 Dec 2026, 1:40:31 PM UTC</sub> | scroll bars stay clear of rounded corners | v1.1.41 | [`e2b8c0e`](https://github.com/jerrin-v/x-cashflow/commit/e2b8c0e9966cc0674466af16c04327ddc94d12cc) |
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
