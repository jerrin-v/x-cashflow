# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 16 Dec 2026, 9:52:39 AM UAE<br><sub>Wed 16 Dec 2026, 5:52:39 AM UTC</sub> | Home cards no longer show on other pages on phones | v1.0.59 | [`49bb4f6`](https://github.com/jerrin-v/x-cashflow/commit/49bb4f6cdc90d5dae0b31429a8b249a7ed7b9dde) |
| Wed 16 Dec 2026, 9:46:36 AM UAE<br><sub>Wed 16 Dec 2026, 5:46:36 AM UTC</sub> | full audit (paging fix, faster long lists, CSS clean-up, tokens, accessibility, CSP) | v1.0.58 | [`b15a497`](https://github.com/jerrin-v/x-cashflow/commit/b15a497a329877af84c7cbba5f586a099675ddeb) |
| Wed 16 Dec 2026, 8:51:46 AM UAE<br><sub>Wed 16 Dec 2026, 4:51:46 AM UTC</sub> | save icon first in the payments table | v1.0.57 | [`014b0fb`](https://github.com/jerrin-v/x-cashflow/commit/014b0fb69d0985cc56f4e899e7fb3cccaa22d644) |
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
