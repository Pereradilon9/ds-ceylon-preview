# DS Ceylon Adventures — website design preview (v4)

A static design prototype for DS Ceylon Adventures' private round tours of Sri Lanka. There's no build step: open `index.html`, or host the folder as-is (for example on GitHub Pages).

## How the page flows

1. **Hero:** one headline and two actions, "Request rates" and "Explore journeys".
2. **Journeys:** a 3D carousel of the five tours. Swipe, use the arrows, or tap a side card. "View itinerary" opens the day-by-day panel.
3. **The route:** the 14-day Grand Round on a 3D satellite map in one fixed-height stage. Step through the days with the chips or arrows, or press Play to tour the route automatically.
4. **Destinations:** six region cards that tilt as you move over them and flip to show their places.
5. **Request rates:** a four-step form covering journey, dates and group, comfort level, and name. It opens WhatsApp or email with the request filled in.
6. **Good to know:** cancellation policy (with a slider), how rates work, and travel FAQs.

## Prices

The site shows no prices. Visitors request rates through the form, and the agency replies with a quote. The visitor's chosen currency and language are included in the request.

## Files

| File | Purpose |
|---|---|
| `index.html` | Layout, styles and behaviour |
| `i18n.js` | Interface translations (EN, DE, FR, ES, RU, ZH, HI), plus language and currency detection |
| `vendor/` | MapLibre GL 4.7.1, stored locally and identical to the official release |
| `img/` | Photography, plus `photo-credits.json` |

## Credits and terms

- Wikimedia Commons photos are credited in the footer under "Photo credits". Keep that credit line. All other photos were supplied by DS Ceylon Adventures.
- Map imagery: Esri World Imagery. Elevation: Mapzen Terrain Tiles on AWS. A production site should use a map provider account (MapTiler or ArcGIS).
- Fonts: Geist and Geist Mono, from Google Fonts.
