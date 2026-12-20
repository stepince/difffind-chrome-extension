# Publication preparation

No screenshots, extension IDs, deployment settings, support contacts, or promotional graphics were copied from the reference extension.

- `overview.txt` is the DiffFind-specific listing copy: paste it into the Detailed description box. Description text does not create clickable links, so the Homepage URL and Support URL fields below matter more than the links in the text.
- Existing marketing icon and wordmark were reused from the DiffFind marketing repository. `sips` generated 16×16, 32×32, 48×48, and 128×128 icons from its `assets/difffind-icon.png`. Blue `#0962ee` and green `#00b58c` match the marketing stylesheet.
- `npm run test:browser` generates a popup preview under `dist/`; it is QA evidence, not a finished store screenshot.

## Updating the listing in the Chrome Web Store (listing-only change)

Use this when only the text or URLs change. No new package is needed, and `manifest.json` and the version stay the same.

1. Open the Developer Dashboard at https://chrome.google.com/webstore/devconsole and sign in with the Google account that published DiffFind Launcher.
2. Click DiffFind Launcher in the item list.
3. Open the **Store listing** tab in the left menu.
4. Replace the **Detailed description** with the contents of `overview.txt`.
5. Under **Additional fields**, set **Homepage URL** (also called Official URL) to `https://difffind.com/` and **Support URL** to `https://difffind.com/` or `support@difffind.com`. If the dashboard asks you to verify the homepage URL, use the Google account that owns difffind.com in Search Console.
6. Click **Save draft**, then **Submit for review**. The old listing stays live until the review passes, which usually takes a few hours to a few days.

To ship new extension code instead, bump `version` in `manifest.json`, build the ZIP, and upload it on the **Package** tab before submitting.

Before submission, confirm brand-asset rights; validate the launcher in regular Chrome on supported operating systems; review current minimum-functionality and store listing requirements; decide whether additional browser-integrated functionality is needed; create accurate screenshots and promotional images; provide verified support and privacy URLs; complete data-use and storage-permission declarations; and review the release ZIP. Store acceptance is not guaranteed for a launcher-only extension.
