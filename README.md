# knockfiber-apex-redirect

Apex redirect for **knockfiber.com** → **https://www.knockfiber.com** (path-preserving, permanent).

- Why: GoDaddy DNS can't ALIAS/flatten an apex CNAME to Railway, and GoDaddy's own
  forwarding drops paths (deep links 404'd). Vercel serves the apex via its static
  anycast A record and 308-redirects every path to the canonical www host on Railway.
- DNS (GoDaddy): `@ A 76.76.21.21` (per Vercel dashboard) · `www CNAME → Railway` (untouched).
- Rollback: restore GoDaddy Forwarding (knockfiber.com → https://www.knockfiber.com, 301)
  + its two A records (15.197.225.128 / 3.33.251.168).
- Same pattern as rclx.us (GoDaddy apex → Vercel).

One file does everything: `vercel.json`.
