# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 13 Dec 2026, 4:18:48 PM UAE<br><sub>Sun 13 Dec 2026, 12:18:48 PM UTC</sub> | project and payment edits now save to the cloud; phone Settings rebuilt like X-Jobs; equal side padding on phone and tablet; tablet payments table no longer cut off | v1.0.32 | [`720b816`](https://github.com/jerrin-v/x-cashflow/commit/720b816163b4a01476a830f0b546a94dcbdc13c9) |
| Sun 13 Dec 2026, 3:53:10 PM UAE<br><sub>Sun 13 Dec 2026, 11:53:10 AM UTC</sub> | main action buttons 240px wide on desktop and tablet; 44px fields and buttons on phones; fixes Save payment squeezed to 32px on phones | v1.0.31 | [`c7aac97`](https://github.com/jerrin-v/x-cashflow/commit/c7aac97fe782507cf3e359c8aca94e648ea6e7d5) |
| Sun 13 Dec 2026, 3:42:49 PM UAE<br><sub>Sun 13 Dec 2026, 11:42:49 AM UTC</sub> | our own dropdown list, calendar and time picker in the X design (the browser's pop-ups never open) | v1.0.30 | [`fba64d8`](https://github.com/jerrin-v/x-cashflow/commit/fba64d8aa8a77fbcf17b3c08076702772fa2b486) |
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
