# Jerrin Varghese — X CashFlow (money tracker)

Website: **https://jerrin-v.github.io/x-cashflow/**

X CashFlow is a private money tracker for the home build. It keeps every payment with its bill, and
measures the spending against the budget, stage by stage.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 18 Dec 2026, 1:57:44 PM UAE<br><sub>Fri 18 Dec 2026, 9:57:44 AM UTC</sub> | focus rings match the controls | v1.0.95 | [`c483f16`](https://github.com/jerrin-v/x-cashflow/commit/c483f16a02c0b63cd6b8d48cc2b0aeaa5c848b49) |
| Fri 18 Dec 2026, 1:46:55 PM UAE<br><sub>Fri 18 Dec 2026, 9:46:55 AM UTC</sub> | fix staying signed in after the browser closes | v1.0.94 | [`5d9e28a`](https://github.com/jerrin-v/x-cashflow/commit/5d9e28a485985ae9a1f2fcde45f80ea303abfead) |
| Fri 18 Dec 2026, 1:41:06 PM UAE<br><sub>Fri 18 Dec 2026, 9:41:06 AM UTC</sub> | sign-in page says why you were signed out | v1.0.93 | [`1108f7d`](https://github.com/jerrin-v/x-cashflow/commit/1108f7d42e933f0831e2fdd086ed01d64db840bf) |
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
