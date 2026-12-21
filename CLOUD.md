# Daily refresh in the cloud (GitHub Actions)

`.github/workflows/daily-refresh.yml` runs the same four steps as
`refresh_and_publish.sh` every day at 06:15 Italian/German winter time, so the
dashboard keeps updating while the Mac is off. It is free (GitHub Actions minutes are
unlimited on public repos, and this job needs ~3 min/day, well inside the 2,000 free
minutes/month if the repo goes private).

It starts from the committed `garmin_data/dashboard_data.json` (the raw
`garmin_data/json/` history only exists on the Mac) and adds the days it fetches.

## One-time setup (on the Mac, ~5 minutes)

**1. Garmin tokens → `GARMIN_TOKENS` secret.** Make sure the Mac login is fresh
(`bash refresh_and_publish.sh` works), then copy the token file to the clipboard:

```
pbcopy < ~/.garminconnect/garmin_tokens.json
```

On GitHub: repo → **Settings → Secrets and variables → Actions → New repository
secret**. Name `GARMIN_TOKENS`, paste, save. Then clear the clipboard: `pbcopy < /dev/null`.

**2. Token-saver key → `SECRETS_PAT` secret.** Garmin can hand out a new refresh token
when the login is refreshed; the workflow saves it back into `GARMIN_TOKENS` so the next
run still works. For that it needs a narrowly scoped GitHub token:

- https://github.com/settings/personal-access-tokens/new (fine-grained token)
- Expiration: 90 days or more. Repository access: **Only select repositories →
  garmin-coach-export**. Permissions → Repository permissions → **Secrets: Read and
  write**. Nothing else.
- Generate, copy, and add it as a second repository secret named `SECRETS_PAT`.

**3. Test it.** Repo → **Actions → Daily Garmin refresh → Run workflow**. A green run
plus a new "Data refresh (cloud) …" commit means it works. This also works from a phone
browser (github.com, "Desktop site" if the button is hidden).

## Living with both the Mac and the cloud job

`refresh_and_publish.sh` now does `git pull --rebase` first, so the Mac builds on top of
the days the cloud added. To stop the Mac's own 06:15 job (recommended, so Garmin
isn't hit twice a day):

```
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.lucacriscuolo.garmincoach.plist
```

## If a run fails

- **"Saved Garmin tokens were rejected"**: the refresh token expired or Garmin revoked
  it. On the Mac run `.venv/bin/python garmin_export.py --login --days 1`, then repeat
  step 1. (This needs the Mac; it can't be done from a phone.)
- **"SECRETS_PAT is not set" warning / token can't be saved**: redo step 2 (the PAT may
  have expired).
- **Rate-limit or Cloudflare errors from Garmin**: Garmin sometimes blocks cloud IPs.
  The next day's run usually succeeds; "Run workflow" retries by hand.

## Privacy note

The repo is public, so Actions run logs are public too. The workflow and scripts only
print dates and day/activity counts there, never tokens, names or health values. Tokens
live only in GitHub secrets and in the runner's temp home folder during the run, and are
deleted at the end. Making the repo private later doesn't change any of this.
