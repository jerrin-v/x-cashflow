# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 13 Dec 2026, 5:27:13 PM UAE<br><sub>Sun 13 Dec 2026, 1:27:13 PM UTC</sub> | even 14px spacing in the payment form (amount hint inside the field) | v1.0.39 | [`de87ade`](https://github.com/jerrin-v/x-cashflow/commit/de87ade915800cf0f5d8fbe14cc48ca09f95db87) |
| Sun 13 Dec 2026, 5:19:45 PM UAE<br><sub>Sun 13 Dec 2026, 1:19:45 PM UTC</sub> | full option text in dropdowns; month and year lists in the calendar; Paid by you tick box with a Paid by name | v1.0.38 | [`499250c`](https://github.com/jerrin-v/x-cashflow/commit/499250ca5afe654805b640008285ab3cd1817633) |
| Sun 13 Dec 2026, 5:02:13 PM UAE<br><sub>Sun 13 Dec 2026, 1:02:13 PM UTC</sub> | pop-ups close only from their buttons; edit shows bills with remove and add; Cancel returns to the payment page | v1.0.37 | [`b16ab8a`](https://github.com/jerrin-v/x-cashflow/commit/b16ab8a7aacf539d112bc63771a8e01bbaee39e1) |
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
