# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Mon 28 Dec 2026, 2:35:08 PM UAE<br><sub>Mon 28 Dec 2026, 10:35:08 AM UTC</sub> | phone backup card in Settings is grey like the cards around it | v1.1.40 | [`d467e2a`](https://github.com/jerrin-v/x-cashflow/commit/d467e2a15364a310abc1736bb157bec3c44af430) |
| Mon 28 Dec 2026, 1:26:31 PM UAE<br><sub>Mon 28 Dec 2026, 9:26:31 AM UTC</sub> | portfolio colours and X Vault components, padding and overflow fixes, table on one line | v1.1.39 | [`feb3be7`](https://github.com/jerrin-v/x-cashflow/commit/feb3be79a79ccc8b01ae9f868a60be2599fb7b10) |
| Mon 28 Dec 2026, 10:05:49 AM UAE<br><sub>Mon 28 Dec 2026, 6:05:49 AM UTC</sub> | buttons and fields 44px, tab switches 48px in every UI size | v1.1.38 | [`de82cd3`](https://github.com/jerrin-v/x-cashflow/commit/de82cd3ede22eec62012c8b2fdade0224910ea3d) |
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
