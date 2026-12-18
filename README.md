# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 18 Dec 2026, 1:08:09 PM UAE<br><sub>Fri 18 Dec 2026, 9:08:09 AM UTC</sub> | popups at most 80% of the screen height | v1.0.90 | [`b9c366f`](https://github.com/jerrin-v/x-cashflow/commit/b9c366fd45c6137d1b686889e368b1483ddfc538) |
| Fri 18 Dec 2026, 1:05:09 PM UAE<br><sub>Fri 18 Dec 2026, 9:05:09 AM UTC</sub> | details for each payment method | v1.0.89 | [`eda8ee7`](https://github.com/jerrin-v/x-cashflow/commit/eda8ee7dd163888aea467e6943b70e3448e7000e) |
| Thu 17 Dec 2026, 1:03:28 PM UAE<br><sub>Thu 17 Dec 2026, 9:03:28 AM UTC</sub> | footer stays at the bottom in Edit | v1.0.88 | [`071db83`](https://github.com/jerrin-v/x-cashflow/commit/071db83cd59baaf859b0cac7573489069affc9d9) |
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
