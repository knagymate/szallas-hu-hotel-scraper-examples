# Szallas.hu Hotel Scraper: Python & JavaScript examples

Download prices, discounts and availability of hotels, apartments and guest houses on Szallas.hu for any destination and travel dates as JSON, CSV or Excel.

Szallas.hu is a Hungarian booking site for stays in Hungary, Croatia and other countries.

These examples use the [Szallas.hu Hotel Scraper](https://apify.com/knagymate/szallas-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Szallas.hu.

## What you get

- **Total price and price per night** in HUF, taxes and fees included (`totalPrice`, `pricePerNight`)
- **Original price and discount** in percent (`originalTotalPrice`, `discountPercent`)
- **Meal plan** and SZÉP card acceptance (`boardType`, `acceptsSzepCard`)
- **Free cancellation** with its last day (`freeCancellation`, `freeCancellationUntil`)
- **Guest score**, number of reviews and star rating (`reviewScore`, `reviewCount`, `starRating`)
- **Property type, city, country** and coordinates (`propertyType`, `address`, `location`)
- **Sold-out properties** stay in the results with a flag (`isSoldOut`)
- **Filters** for price, guest score, meal plan, wellness, Budapest district and more (`maxPrice`, `minReviewScore`, `boardTypes`, `wellness`, `budapestDistricts`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Hotels and revenue managers:** follow the prices of competitors in your town for the dates that matter to you
- **Travel agencies:** find discounted spa and half-board offers for a weekend
- **Apartment and guest house owners:** compare your nightly price with similar places nearby
- **Market analysts:** measure prices and sold-out properties by town, property type or season

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Budapest",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/szallas-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("pricePerNight"), item.get("reviewScore"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Budapest",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/szallas-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.pricePerNight, item.reviewScore);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 properties or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Track competitor rates | Half-board prices of hotels in and around the spa town of Hévíz for one weekend. Run it on a schedule to see how rates move. | [competitor-rates.json](examples/competitor-rates.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |
| Find the biggest discounts | 4-star hotels in Budapest for a weekend in the biggest-discount order of the site, with the original price next to the current one. Hotels without a discount come last. | [biggest-discounts.json](examples/biggest-discounts.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |
| Find cheap, well-rated hotels in central Budapest | Lowest prices first in districts V, VI and VII, with a guest score of at least 8 and free cancellation. | [budapest-districts.json](examples/budapest-districts.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |
| Price a family week at Lake Balaton | Places near a beach for two adults and two children in July, up to 100,000 HUF a night for the whole family. | [balaton-family-week.json](examples/balaton-family-week.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |
| Benchmark an apartment in Croatia | Apartments in Crikvenica with a guest score of at least 9, for four adults and a week in June, lowest price first. | [croatia-apartments.json](examples/croatia-apartments.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |
| Measure demand on a holiday weekend | Hotels and pensions in and around Eger at Easter. Count the rows where `isSoldOut` is true and repeat the search as the date gets closer. | [holiday-availability.json](examples/holiday-availability.json) | [Run it](https://apify.com/knagymate/szallas-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new prices to Google Sheets or Slack and compare `totalPrice` by `propertyId`.
- **Apify API**: start runs and read results from your own code, as in the scripts above.
- **AI agents**: let an assistant search Hungarian stays through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What can I search for?** A city, region, lake or country in `search`, for example `Budapest`, `Balaton` or `Horvátország` (Croatia). You can also paste the link of a results page into `searchUrl`, for example `https://szallas.hu/budapest/hotelek?checkin=2027-01-10&checkout=2027-01-12&adults=2`. Single property names and pages are not supported.

**Which dates are used if I leave them empty?** A one-night stay seven days from the day of the run. A stay can be up to 30 nights long.

**Why do I see places outside my town?** For smaller towns Szallas.hu also lists places nearby. `distanceKm` is filled for these rows, so you can filter them out. Or set `maxDistanceFromCenterKm` to `1`, `3` or `5`, which leaves out places farther from the center.

**Why are some prices empty?** Sold-out properties stay in the results with `isSoldOut` set to true and have no price. All other prices are in Hungarian forints (HUF).

**Can two runs of the same search show different prices?** Yes. Szallas.hu has lower, mobile-only prices for some properties, often about 10% less, and a run can return either price. Compare several runs before you act on a small change.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Szallas.hu and with the privacy laws that apply to you, for example because the name of a small guest house can be the name of its owner.

## Related Actors by the same author

- [Szallas.hu Reviews Scraper](https://apify.com/knagymate/szallas-reviews-scraper): full guest reviews.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices on Agoda.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/szallas-scraper/issues). The [Store page](https://apify.com/knagymate/szallas-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
