# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 16 Dec 2026, 12:05:54 PM UAE<br><sub>Wed 16 Dec 2026, 8:05:54 AM UTC</sub> | Add payment at the right end of the toolbar | v1.0.67 | [`aae8d71`](https://github.com/jerrin-v/x-cashflow/commit/aae8d71e908df8c82598d3f94f0655dae995c81d) |
| Wed 16 Dec 2026, 11:58:07 AM UAE<br><sub>Wed 16 Dec 2026, 7:58:07 AM UTC</sub> | sort arrows on Home's table too, and clearer | v1.0.66 | [`14f3839`](https://github.com/jerrin-v/x-cashflow/commit/14f38398d0ff0ec69b999c639105c3846dd208fb) |
| Wed 16 Dec 2026, 11:47:23 AM UAE<br><sub>Wed 16 Dec 2026, 7:47:23 AM UTC</sub> | Archive page, view switch everywhere, sortable list headers, cards without buttons, menus close outside | v1.0.65 | [`fa30e23`](https://github.com/jerrin-v/x-cashflow/commit/fa30e23514785f0e28418493136b0ffed1e97d69) |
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
