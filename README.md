# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 18 Dec 2026, 3:01:19 PM UAE<br><sub>Fri 18 Dec 2026, 11:01:19 AM UTC</sub> | toast text shows again | v1.0.99 | [`5a16c91`](https://github.com/jerrin-v/x-cashflow/commit/5a16c9119a3a2acdfa03de3d0681a7c5cbd3877f) |
| Fri 18 Dec 2026, 2:55:24 PM UAE<br><sub>Fri 18 Dec 2026, 10:55:24 AM UTC</sub> | receipt with or without bills | v1.0.98 | [`64894c5`](https://github.com/jerrin-v/x-cashflow/commit/64894c5703c4d4abe399bec0d4587703d38b95ca) |
| Fri 18 Dec 2026, 2:20:07 PM UAE<br><sub>Fri 18 Dec 2026, 10:20:07 AM UTC</sub> | bill photos in the receipt PDF | v1.0.97 | [`d626d02`](https://github.com/jerrin-v/x-cashflow/commit/d626d025d34210aa72659af1813e9512d7d268b2) |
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
