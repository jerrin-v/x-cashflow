# Restore X CashFlow from this backup

The app and its source are in `backup/x-cashflow.tar.gz.age`, sealed with [age](https://age-encryption.org).
To open it you need the private key (kept outside this repo). Install age first: `brew install age` on a Mac,
`apt-get install age` on Linux.

## 1. Open it on a computer

```sh
mkdir x-cashflow-src
age -d -i /path/to/X-CashFlow-private-key.txt backup/x-cashflow.tar.gz.age | tar -xz -C x-cashflow-src
```

`x-cashflow-src/index.html` is the page exactly as published. Never commit the opened files back into this repo.

## 2. Publish it as a website again

The **Publish site** workflow (`.github/workflows/publish.yml`) opens the backup with the `SITE_BACKUP_KEY`
secret, checks and builds the page with the backup's own `tools/site-build.mjs`, and puts it on GitHub Pages
after every push to main, at `https://jerrin-v.github.io/x-cashflow/`. A new repo or account needs the
repository secret named in the workflow first, and one setting, made once:
**Settings → Pages → Build and deployment → Source: GitHub Actions**. Then **Actions → Publish site → Run
workflow**, and put the new address on the `Website:` line at the top of the README and in the repo's About box.
The data is not in this repo: it stays in the owner's own database, and signing in on the page reaches it again.

## 3. Rebuild the live app

Publish `index.html` as a new claude.ai artifact (no capabilities needed). Inside claude.ai the page cannot
reach the database, so it runs as a preview on sample figures; the website is the signed-in app.

## 4. Change it and seal it again

Open the backup (step 1) in a folder outside this repo, change `src/`, build with `python3 src/build.py`,
run `npm test`, then seal the folder into `backup/` and push:

```sh
sh tools/pack.sh /path/to/x-cashflow-src
```

Sealing needs only the public key in `keys/backup-recipient.txt`.

## Lost the key?

The backup can't be opened without it, so keep a copy of the key file. With a readable copy of the app folder
still at hand, make a new key pair, replace `keys/backup-recipient.txt`, seal the folder again and replace the
matching repository secret.
