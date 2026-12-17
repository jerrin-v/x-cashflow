# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Thu 17 Dec 2026, 11:58:27 AM UAE<br><sub>Thu 17 Dec 2026, 7:58:27 AM UTC</sub> | floating + always shown again | v1.0.83 | [`5d285ac`](https://github.com/jerrin-v/x-cashflow/commit/5d285acc69fab78d915127d79a330bd4f911f8bb) |
| Thu 17 Dec 2026, 11:55:30 AM UAE<br><sub>Thu 17 Dec 2026, 7:55:30 AM UTC</sub> | smooth scrolling, system page scrollbar, + fades before the footer | v1.0.82 | [`2c06ef2`](https://github.com/jerrin-v/x-cashflow/commit/2c06ef2cebb25318ffaede6adf812aa172c5e0fb) |
| Thu 17 Dec 2026, 11:39:40 AM UAE<br><sub>Thu 17 Dec 2026, 7:39:40 AM UTC</sub> | + fades out at the footer | v1.0.81 | [`07937b0`](https://github.com/jerrin-v/x-cashflow/commit/07937b0feee5c9ce4c57bde990015ee630710f84) |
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
