# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 16 Dec 2026, 3:06:17 PM UAE<br><sub>Wed 16 Dec 2026, 11:06:17 AM UTC</sub> | solid green / yellow Last backup box | v1.0.77 | [`8e3a10d`](https://github.com/jerrin-v/x-cashflow/commit/8e3a10d3923792be68cb22eaac462e423d6a9c16) |
| Wed 16 Dec 2026, 3:04:40 PM UAE<br><sub>Wed 16 Dec 2026, 11:04:40 AM UTC</sub> | green / yellow Last backup box | v1.0.76 | [`1e8b7c5`](https://github.com/jerrin-v/x-cashflow/commit/1e8b7c5456aef4b6ec8092d3cd7096ad365d6ffa) |
| Wed 16 Dec 2026, 3:01:53 PM UAE<br><sub>Wed 16 Dec 2026, 11:01:53 AM UTC</sub> | Last backup card on phones | v1.0.75 | [`72b7db2`](https://github.com/jerrin-v/x-cashflow/commit/72b7db257544e94a1469c21e29f309a67dce6ce9) |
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
