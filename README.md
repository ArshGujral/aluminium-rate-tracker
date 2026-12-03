# Aluminium Rate Tracker

Source for the Aluminium Rate Tracker page: a daily MCX aluminium close, turned into
winding wire prices by gauge, with a log of supplier quotes.

## What is here

- `index.html` — the page, served by GitHub Pages at https://arshgujral.github.io/aluminium-rate-tracker/.
  It opens behind a PIN and reads the rates from `data.json`; the supplier quotes and markup come from
  the quotes worker after the PIN is accepted, so they never sit in this public repository.
- `data.json` — the daily rates (public market data), written by the update program.
- `worker/quotes-worker.js` — the Cloudflare Worker that checks the PIN and keeps the quotes and markup.
- `scripts/update_rates.py` and `.github/workflows/update-rates.yml` — the program that keeps
  the rates current. It reads Dhan, Groww, Moneycontrol and MCX Live (with 5paisa for the previous close)
  and writes a rate only when two of them agree. It can also be started by hand from the Actions tab.

## Running it on your own computer

On Windows, double-click `start-local.bat`. It downloads the latest saved rates, checks the MCX
rate once, and opens the tracker at http://localhost:8765/. It needs Python installed. Keep its
window open while you use the tracker and close it to stop.

## Pricing rules on the page

| Gauge | Before tax | With tax |
|---|---|---|
| Up to 32 SWG | MCX close + markup % | + tax %, rounded up to the next rupee |
| 33 SWG | MCX close + its own markup % | same |
| 38 SWG | MCX close + its own markup % | same |

The markup is editable on the page and saved through the quotes worker, so it is the same on every
device. Tax starts at 18% and each device keeps its own change.

## Learning the markup from supplier quotes

Each logged quote gives a markup over MCX (quote before tax divided by the MCX rate).
When learning is on, a gauge's markup is the average of its last 5 quotes; a gauge with
no quotes uses the markup typed in. Quotes are saved through the quotes worker.

## Buying signal

Compares the latest close with the last 30 logged days: "Buy" when it is at least 1%
below their average and in the bottom third of their range, "Don't buy extra" when at
least 1% above and in the top third. It describes past prices only and is not a forecast.
