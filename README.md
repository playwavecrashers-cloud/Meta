# Wavecrashers Netlify Redirect

This is a single-file deploy for Netlify that deep-links to the Steam app and falls back to the Steam web store with UTM tracking.

## How it works
- Tries to open `steam://store/3664090` immediately.
- After ~1.6s, it falls back to the web store with UTM params.
- Any query parameters you add to your Netlify URL will be merged into the fallback URL. Example:
  - `https://YOUR-SITE.netlify.app/?adset=A&creative=1`
  - Fallback will become: `.../Wavecrashers/?utm_source=meta&utm_medium=ad&utm_campaign=wishlist_mobile&adset=A&creative=1`

## Edit defaults
Open `index.html` and change these if needed:
- Default UTM values in `buildFallbackUrl()`.
- The fallback timeout (1600 ms) in `setTimeout(...)`.

## Deploy (60 seconds)
1. Go to https://app.netlify.com → **Add new site** → **Deploy manually**.
2. Drag & drop this entire folder (or its contents) into the drop zone.
3. Netlify will give you a temporary URL like `https://brave-surf-12345.netlify.app`.
4. Test on mobile with Steam installed (should open Steam). Without Steam installed (or on desktop), it opens the web store.
5. (Optional) Click **Site settings** → **Site name** to rename the URL, e.g., `https://wavecrashers-steam.netlify.app`.

## Use in Meta ads
- Put the Netlify URL into your ad destination.
- Optionally append tracking params per ad set: `?adset=A&ad=1`.
