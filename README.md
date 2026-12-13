# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 13 Dec 2026, 7:09:22 PM UAE<br><sub>Sun 13 Dec 2026, 3:09:22 PM UTC</sub> | currency rate reads the natural way round, built-in rates offline, reversed-rate guard | v1.0.49 | [`c44ae5f`](https://github.com/jerrin-v/x-cashflow/commit/c44ae5f8e38d90113ce4373f97ae4de3f9527fff) |
| Sun 13 Dec 2026, 7:00:56 PM UAE<br><sub>Sun 13 Dec 2026, 3:00:56 PM UTC</sub> | Edit this project in the header menu | v1.0.48 | [`c1fa7a5`](https://github.com/jerrin-v/x-cashflow/commit/c1fa7a5c4111e29e559b165e5e7eeeb0f3dfadb0) |
| Sun 13 Dec 2026, 6:56:28 PM UAE<br><sub>Sun 13 Dec 2026, 2:56:28 PM UTC</sub> | project actions in a dots menu in Settings; each project's budget in its own currency | v1.0.47 | [`f17f3f1`](https://github.com/jerrin-v/x-cashflow/commit/f17f3f1128894b355c66dc358524dcb51672bee5) |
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
