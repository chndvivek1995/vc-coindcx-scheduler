# VC CoinDCX scheduler

Runs `.github/workflows/notify.yml` a few minutes after each 4-hour candle close.
It calls `https://coindcx-bearish-scanner.vercel.app/api/notify`, which scans all
CoinDCX Futures pairs and sends a push notification for any new bearish signal.

- Secret `NOTIFY_SECRET` must equal the `CRON_SECRET` env var on the Vercel project.
- Run it by hand from the Actions tab ("Run workflow") to test.
