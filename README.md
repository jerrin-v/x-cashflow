# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 23 Dec 2026, 7:03:47 PM UAE<br><sub>Wed 23 Dec 2026, 3:03:47 PM UTC</sub> | phone Saved and Trash in Settings | v1.1.33 | [`065a33f`](https://github.com/jerrin-v/x-cashflow/commit/065a33ff1d6122d2ec57bbee9d279fb1d4a33099) |
| Wed 23 Dec 2026, 12:24:59 PM UAE<br><sub>Wed 23 Dec 2026, 8:24:59 AM UTC</sub> | Simple / Detailed as checkboxes | v1.1.32 | [`2df5ff9`](https://github.com/jerrin-v/x-cashflow/commit/2df5ff942b43db9d94c30afb5f5685218291759a) |
| Wed 23 Dec 2026, 12:12:18 PM UAE<br><sub>Wed 23 Dec 2026, 8:12:18 AM UTC</sub> | Simple stage report, no budget in PDFs | v1.1.31 | [`8f32998`](https://github.com/jerrin-v/x-cashflow/commit/8f329981466e0359ba22142823a83e988ecc2898) |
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
