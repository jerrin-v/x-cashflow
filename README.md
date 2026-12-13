# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 13 Dec 2026, 6:39:08 PM UAE<br><sub>Sun 13 Dec 2026, 2:39:08 PM UTC</sub> | no starter-list line under Project type | v1.0.44 | [`c29df6d`](https://github.com/jerrin-v/x-cashflow/commit/c29df6d69dedd20d94b23916841ffc615779315e) |
| Sun 13 Dec 2026, 6:33:57 PM UAE<br><sub>Sun 13 Dec 2026, 2:33:57 PM UTC</sub> | currency per project beside the total budget; Project type under Name | v1.0.43 | [`1860416`](https://github.com/jerrin-v/x-cashflow/commit/1860416c16b0d0014ed46896c7572dbe26552036) |
| Sun 13 Dec 2026, 6:30:08 PM UAE<br><sub>Sun 13 Dec 2026, 2:30:08 PM UTC</sub> | Other is always in the stage / category dropdown | v1.0.42 | [`e05f20b`](https://github.com/jerrin-v/x-cashflow/commit/e05f20b9ffdd8b2b06c29fd56c09db581793e0bb) |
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
