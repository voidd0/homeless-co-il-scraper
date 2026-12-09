# Homeless.co.il Scraper: export to CSV or JSON with Python, Node.js or curl

Homeless.co.il scraper for Israeli property ads: homes to buy or rent and commercial property, from owners and agencies, with price, rooms, floor, area, city, neighborhood, street, features, entry date, photos and agency descriptions. Filter by city, price or rooms.

This repository has ready scripts for the [Homeless.co.il Scraper: Israel Homes for Sale and Rent](https://apify.com/v0iddo/homeless-co-il-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/homeless-co-il-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "cities": [
    "Tel Aviv"
  ],
  "dealType": "rent",
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `cities` | array | Where to look: Israeli cities in English (Tel Aviv, Haifa, Beersheba) or in Hebrew as Homeless writes them, or Israel for the whole country. |
| `dealType` | string | Homes to rent, homes to buy, or commercial property (offices, shops, halls and more, to rent and for sale). |
| `listedBy` | string | Private owners, agencies or both: Homeless keeps them on separate lists, read one after the other page by page. |
| `minPrice` | integer | Skip ads asking less (monthly rent for rentals). |
| `maxPrice` | integer | Skip ads asking more (monthly rent for rentals). |
| `minRooms` | number | Homes with at least this many rooms (3.5 works). |
| `maxRooms` | number | Homes with at most this many rooms. |
| `neighborhood` | string | Only ads whose neighborhood or street holds one of these words, in Hebrew as the ads write them (separate several with commas). |
| `includeDetails` | boolean | On: each ad's own page is read for the area, floor of floors, features (elevator, balcony, parking, safe room, air conditioning and more), payments, municipa... |
| `maxListingsPerCity` | integer | The most ads a run takes from each city or link (owners and agencies together). |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input already returned, so a scheduled run gives each new row once. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "listingId": "rent-750563",
  "url": "https://www.homeless.co.il/rent/viewad,750563.aspx",
  "dealType": "rent",
  "category": "residential",
  "listedBy": "private",
  "agency": null,
  "propertyType": "דירה",
  "propertyTypeEn": "apartment",
  "city": "תל אביב יפו",
  "neighborhood": "צפון הישן",
  "street": "בן יהודה",
  "rooms": 3,
  "floor": 1,
  "floorsInBuilding": 5,
  "areaM2": 75,
  "price": 12500,
  "currency": "ILS",
  "entry": "immediate",
  "updatedAt": "2026-12-09",
  "features": [
    "ריהוט",
    "מעלית",
    "מזגן: מיני מרכזי",
    "מרפסת: 1",
    "ממד"
  ],
  "hasElevator": true,
  "hasBalcony": true,
  "hasParking": false,
  "hasSecureRoom": true,
  "hasAC": true,
  "isFurnished": true,
  "isRenovated": true,
  "hasStorage": false,
  "paymentsPerYear": 12,
  "propertyTaxBimonthly": 750,
  "description": null,
  "imageUrl": "https://uploads.homeless.co.il/rent/202611/nvFile5468921.jpeg",
  "images": [
    "https://uploads.homeless.co.il/rent/202611/nvFile5468921.jpeg",
    "https://uploads.homeless.co.il/rent/202611/nvFile5468922.jpeg",
    "https://uploads.homeless.co.il/rent/202611/nvFile5468923.jpeg",
    "https://uploads.homeless.co.il/rent/202611/nvFile5468920.jpeg",
    "https://uploads.homeless.co.il/rent/202611/nvFile5468919.jpeg"
  ],
  "hasDetails": true,
  "foundOn": "https://www.homeless.co.il/rent/city=%D7%AA%D7%9C%20%D7%90%D7%91%D7%99%D7%91",
  "scrapedAt": "2026-12-09T02:42:59Z"
}
```

Fields: `listingId`, `url`, `dealType`, `category`, `listedBy`, `agency`, `propertyType`, `propertyTypeEn`, `city`, `neighborhood`, `street`, `rooms`, `floor`, `floorsInBuilding`, `areaM2`, `price`, `currency`, `entry`, `updatedAt`, `features`, `hasElevator`, `hasBalcony`, `hasParking`, `hasSecureRoom`, `hasAC`, `isFurnished`, `isRenovated`, `hasStorage`, `paymentsPerYear`, `propertyTaxBimonthly`, `description`, `imageUrl`, `images`, `hasDetails`, `foundOn`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/homeless-co-il-scraper').call({"cities": ["Tel Aviv"], "dealType": "rent", "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~homeless-co-il-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"cities": ["Tel Aviv"], "dealType": "rent", "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$3.82 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
