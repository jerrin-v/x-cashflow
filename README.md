# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 19 Dec 2026, 11:04:22 PM UAE<br><sub>Sat 19 Dec 2026, 7:04:22 PM UTC</sub> | phone Home shortcuts below Recent with Budget, + on Home, full Profile name in the greeting, bolder titles and project switcher, line above Sign out | v1.1.18 | [`e3c02e0`](https://github.com/jerrin-v/x-cashflow/commit/e3c02e0c58089e4edbc1445bc0aa7f36aa254a88) |
| Sat 19 Dec 2026, 10:21:12 PM UAE<br><sub>Sat 19 Dec 2026, 6:21:12 PM UTC</sub> | phone bottom bar icon on one even yellow, Add payment one weight bolder | v1.1.17 | [`bea94b2`](https://github.com/jerrin-v/x-cashflow/commit/bea94b2d1b1e237a7cdb4555ad1dbe194fb5b2b5) |
| Sat 19 Dec 2026, 9:59:33 PM UAE<br><sub>Sat 19 Dec 2026, 5:59:33 PM UTC</sub> | App info redesign with Check for updates, sign-in details in Profile, two phone UI sizes | v1.1.16 | [`f7e87dd`](https://github.com/jerrin-v/x-cashflow/commit/f7e87ddc0c35cf46c0ac9a985b5111f56bb4dc5c) |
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
