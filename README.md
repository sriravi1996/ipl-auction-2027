# IPL 2027 Auction Tracker

Live tracker for the TATA IPL 2027 player auction, held on Wednesday, December 16, 2026 at ITC Grand Goa, Goa (11:00 AM IST).

Live site: https://sriravi1996.github.io/ipl-auction-2027/

## What it shows

- A league overview tab: purse remaining by team, auction spend by team, top 10 buys chart, squad role mix per team, and a latest buys feed.
- One tab per team (CSK, MI, RCB, KKR, SRH, DC, GT, RR, PBKS, LSG): players bought at the auction with price, role and photo, replacement signings, retained players with retention price where publicly reported, players released before the auction, purse start / spent / remaining, squad size and overseas count.

## How it works

The page is a single static `index.html` that renders everything from `data.json` in the same folder. During the auction, only `data.json` changes; the page re-reads it every 60 seconds. See `UPDATE_NOTES.md` in the project workspace for the exact update procedure and data schema.

## Data and sources

Pre-auction data (retentions, releases, purses, slots) comes from the Wisden IPL 2027 retention list of November 17, 2026, cross-checked against the IPL official pre-auction ledger reported by the Economic Times on December 11, 2026: salary cap INR 130 crore per team, total purse INR 295.60 crore, 184 players retained (55 overseas), 66 slots open (25 overseas), 282 players in the final auction list. All prices are in INR crore. No figure is shown unless it appeared in a published source.
