# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 26 Dec 2026, 10:13:39 AM UAE<br><sub>Sat 26 Dec 2026, 6:13:39 AM UTC</sub> | loading card on start, shown at least 5 seconds | v1.1.37 | [`5c0b006`](https://github.com/jerrin-v/x-cashflow/commit/5c0b0066a9b1860f3d9d65b87b8884c9bd315dce) |
| Fri 25 Dec 2026, 12:57:46 PM UAE<br><sub>Fri 25 Dec 2026, 8:57:46 AM UTC</sub> | profile picture, Devices page | v1.1.35 | [`06a2d11`](https://github.com/jerrin-v/x-cashflow/commit/06a2d1143eacab6e36982f0139a716efeb67e05f) |
| Fri 25 Dec 2026, 9:40:22 AM UAE<br><sub>Fri 25 Dec 2026, 5:40:22 AM UTC</sub> | X Vault design revamp, phone Trash fix | v1.1.34 | [`f60e9ef`](https://github.com/jerrin-v/x-cashflow/commit/f60e9ef2003cb5d6865d9e3adaeb88a74a26dc9c) |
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
