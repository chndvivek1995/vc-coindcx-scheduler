# VC CoinDCX scheduler

Every 5 minutes, `.github/workflows/notify.yml` calls
`https://coindcx-bearish-scanner.vercel.app/api/notify`, which scans all CoinDCX
Futures pairs and sends push notifications:

- **⚠ Forming**: a bearish pattern is appearing on the live, still-open 4h candle
- **✅ Confirmed**: the 4h candle closed with the pattern

`keepalive.yml` makes an empty commit monthly so GitHub doesn't pause the schedule.

- Secret `NOTIFY_SECRET` must equal the `CRON_SECRET` env var on the Vercel project.
  It is stored as an encrypted Actions secret and never appears in this repo.
- Run it by hand from the Actions tab ("Run workflow") to test.
