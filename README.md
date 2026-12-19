# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 19 Dec 2026, 12:08:24 PM UAE<br><sub>Sat 19 Dec 2026, 8:08:24 AM UTC</sub> | bill thumbnails stay rounded squares on phones | v1.1.12 | [`3f5c1e7`](https://github.com/jerrin-v/x-cashflow/commit/3f5c1e7d14536ca20e5e91ef6196335e643d9586) |
| Sat 19 Dec 2026, 11:22:29 AM UAE<br><sub>Sat 19 Dec 2026, 7:22:29 AM UTC</sub> | smaller type on phones, regular-weight titles | v1.1.11 | [`3c2840f`](https://github.com/jerrin-v/x-cashflow/commit/3c2840fddb88634b9d803151ef72e1919887d6f5) |
| Sat 19 Dec 2026, 10:38:57 AM UAE<br><sub>Sat 19 Dec 2026, 6:38:57 AM UTC</sub> | phone redesign, Faculty Glyphic, new splash and sign-in, Total card, receipt fixes | v1.1.9 | [`0907a89`](https://github.com/jerrin-v/x-cashflow/commit/0907a89bbaf49a1705a32505b7c5e552e4e106d5) |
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
