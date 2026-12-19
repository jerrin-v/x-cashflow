# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 19 Dec 2026, 10:38:57 AM UAE<br><sub>Sat 19 Dec 2026, 6:38:57 AM UTC</sub> | phone redesign, Faculty Glyphic, new splash and sign-in, Total card, receipt fixes | v1.1.9 | [`0907a89`](https://github.com/jerrin-v/x-cashflow/commit/0907a89bbaf49a1705a32505b7c5e552e4e106d5) |
| Fri 18 Dec 2026, 9:54:39 PM UAE<br><sub>Fri 18 Dec 2026, 5:54:39 PM UTC</sub> | smaller sign-in heading | v1.1.2 | [`b808a6e`](https://github.com/jerrin-v/x-cashflow/commit/b808a6eef28a69983e4b61a1bbf7d16a13f2b345) |
| Fri 18 Dec 2026, 3:17:22 PM UAE<br><sub>Fri 18 Dec 2026, 11:17:22 AM UTC</sub> | settings fields under their headings | v1.1.1 | [`8e8969a`](https://github.com/jerrin-v/x-cashflow/commit/8e8969ad9784328d059bca96395f43741096a94e) |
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
