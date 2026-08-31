# Wolfnest Market Stats Feed

Monthly Utah rental and sales market statistics published by Wolfnest
Property Management (wolfnest.com).

- `stats.json` -- the feed. Schema and usage rules:
  see docs/website-feed-spec.md in the Wolfnest engineering repo.
- Updated monthly (around the 5th), covering the prior calendar month.
- Sources: WFRMLS closed-transaction aggregates (sales) and RentCast
  market data (asking rents), aggregate statistics only, computed by
  Wolfnest. null means not available -- never zero.
