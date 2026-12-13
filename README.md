# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 13 Dec 2026, 3:34:14 PM UAE<br><sub>Sun 13 Dec 2026, 11:34:14 AM UTC</sub> | one standard for every round icon button (36px circle, 16px icon): header gear, payment page tools, every close, back buttons, filter icon, row menu | v1.0.29 | [`008aaf4`](https://github.com/jerrin-v/x-cashflow/commit/008aaf497e119779f2b5fc5e18ae45626507b92f) |
| Sun 13 Dec 2026, 3:27:00 PM UAE<br><sub>Sun 13 Dec 2026, 11:27:00 AM UTC</sub> | renumbered (last place runs to 99); receipt PDF redesign; payment page shows every receipt field; bill thumbnails with viewer; mobile number in Profile; Download receipt; gauge decimal; popup icon sizes; form footer; control polish | v1.0.27 | [`4a59442`](https://github.com/jerrin-v/x-cashflow/commit/4a5944249839f5847624f71fd20c3a15a3bf5045) |
| Sun 13 Dec 2026, 2:38:44 PM UAE<br><sub>Sun 13 Dec 2026, 10:38:44 AM UTC</sub> | phone and tablet build on the X-Jobs rules (bottom tab bar, card rows, full-page dialogs); confirmation PDF download; row dot menu; archive; projects; floating add; favicon; corrected numbering | v1.0.17 | [`2e71bb3`](https://github.com/jerrin-v/x-cashflow/commit/2e71bb33d8ae9fe1c3b1161a8964b7d5561fe95a) |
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
