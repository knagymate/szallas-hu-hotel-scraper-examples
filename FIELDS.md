# Input and output fields of the Szallas.hu Hotel Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string | `Budapest` | City, region, lake or country as you would type it into the Szallas.hu search box, e.g. Budapest, Hévíz, Balaton, Eger or Horvátország (Croatia). Hungarian or English place names both work for most destinations. |
| `searchUrl` | string | – | Full URL of a Szallas.hu search results page, e.g. https://szallas.hu/budapest/hotelek?checkin=2027-01-10&checkout=2027-01-12&adults=2. It overrides the destination, dates, guests, filters and sorting. |
| `maxItems` | integer | `100` | Maximum number of properties to scrape. Szallas.hu shows 50 properties per page. |
| `checkIn` | string | – | Check-in date, YYYY-MM-DD. Leave both dates empty to search a 1-night stay 7 days from today. |
| `checkOut` | string | – | Check-out date, YYYY-MM-DD, later than the check-in date (max. 30 nights). |
| `rooms` | integer | `1` | Number of rooms (or apartments) to book. From 1 to 10. |
| `adults` | integer | `2` | Number of adults, at least one per room. From 1 to 30. |
| `childrenAges` | array | – | Age of each child traveling (0–17), e.g. [5, 8] for two children. Leave empty for no children. |
| `sortBy` | string | `recommended` | Order of the results, as on the Szallas.hu results page. One of `recommended`, `review_score`, `price_low_to_high`, `price_high_to_low`, `biggest_discount`. |
| `minPrice` | integer | – | Lowest price per night for the whole party, taxes and fees included, in Hungarian forints (HUF). |
| `maxPrice` | integer | – | Highest price per night for the whole party, taxes and fees included, in Hungarian forints (HUF). |
| `minReviewScore` | string | `any` | Only properties rated at least this well by guests (scale 1–10). One of `any`, `good`, `very_good`, `excellent`. |
| `propertyTypes` | array | – | Only these property types. Leave empty for all types. Any of `hotel`, `apartment`, `guest_house`, `pension`, `inn`, `hostel`, `youth_hostel`, `holiday_home`, `chalet`, `villa`, `motel`, `holiday_resort`, `rural_tourism`. |
| `starRating` | array | – | Only hotels with any of these official star ratings. Any of `2`, `3`, `4`, `5`. |
| `boardTypes` | array | – | Only offers with any of these meal plans. Any of `no_board`, `breakfast`, `half_board`, `full_board`, `all_inclusive`, `soft_all_inclusive`. |
| `freeCancellation` | boolean | `false` | Only offers that can be cancelled free of charge. |
| `noPrepayment` | boolean | `false` | Only offers that need no payment in advance. |
| `bookableOnline` | boolean | `false` | Only properties that can be booked instantly on Szallas.hu (no enquiry needed). |
| `szepCards` | array | – | Only properties that accept any of these Hungarian SZÉP (Széchenyi) leisure cards. Any of `otp`, `mbh`, `kh`. |
| `wellness` | array | – | Only properties with all of these wellness facilities. Any of 17 values, such as `pool`, `indoor_pool`, `outdoor_pool`, `swimming_pool`. |
| `facilities` | array | – | Only properties with all of these facilities. Any of `private_parking`, `wifi`, `wheelchair_accessible`, `disabled_parking`, `ev_charging`, `private_beach`, `private_jetty`. |
| `roomAmenities` | array | – | Only properties whose rooms have all of these amenities. Any of `air_conditioning`, `hair_dryer`, `washing_machine`, `fireplace`, `hot_tub`, `workspace`. |
| `features` | array | – | Only properties with all of these features. Any of `wellness`, `entire_home`, `private_bathroom`, `kitchen`, `shower`, `bathtub`, `balcony`, `bbq_grill`, `baby_friendly`, `pets_stay_free`, `online_payment`, `member_discounts`. |
| `familyFacilities` | array | – | Only properties with all of these facilities for babies and children. Any of `cot`, `high_chair`, `baby_feeding_set`, `baby_food_warming`, `baby_toys`, `babysitting`, `playroom`, `playground`, `trampoline`, `kids_pool`, `indoor_paddling_pool`. |
| `petsAllowed` | array | – | Only properties that allow all of these pets. Any of `dog`, `cat`. |
| `bedTypes` | array | – | Only properties that offer all of these bed types. Any of `double_bed`, `twin_beds`. |
| `staffLanguages` | array | – | Only properties whose staff speaks any of these languages. Any of `hungarian`, `english`. |
| `maxDistanceFromCenterKm` | string | `any` | Only properties within this distance of the city center. One of `any`, `1`, `3`, `5`. |
| `beachProximity` | array | – | Only properties within 1 km of a beach. `any_beach` works for lakes such as Lake Balaton; `sandy_beach` and `pebble_beach` for seaside destinations such as Croatia. Selected values must all match. Any of `any_beach`, `sandy_beach`, `pebble_beach`. |
| `budapestDistricts` | array | – | Only properties in any of these Budapest districts (for Budapest searches). Any of 23 values, such as `I`, `II`, `III`, `IV`. |
| `includeAllPhotos` | boolean | `false` | Also return the photo gallery of every property, which makes the run slower. Off: only the main photo is returned. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Values that Szallas.hu does not show are empty, and so are the prices of sold-out properties.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | integer | Szallas.hu ID of the property. | `458637` |
| `name` | string | Name of the property. | `Hotel Villa Völgy Eger` |
| `url` | string | Property page on Szallas.hu with your dates and guests. | `https://szallas.hu/hotel-villa-volgy-eger?adults=2&checkin=2…` |
| `propertyType` | string | Kind of property, with the same values as the propertyTypes input, e.g. hotel, apartment or guest_house. | `hotel` |
| `starRating` | integer | Official star rating. Null when the property has none. | `4` |
| `isSuperior` | boolean | True when the property has the superior grade. | `false` |
| `image` | string | URL of the main photo. | `https://i.wpimg.pl/500x500/wphcdn.cloud/direv/media/hotels/4…` |
| `images` | array | Photo URLs: the main photo, or the photo gallery when includeAllPhotos is on. | `https://i.wpimg.pl/500x500/wphcdn.cloud/direv/media/hotels/4…` |
| `photoCount` | integer | Number of photos on the search results card. | `5` |
| `address` | object | Where the property is. |  |
| `address.country` | string | Country, in English, e.g. Hungary. | `Hungary` |
| `address.city` | string | City or village. | `Eger` |
| `address.locationText` | string | Location as shown on Szallas.hu, in Hungarian. Nearby listings include the distance. | `Eger` |
| `location` | object | GPS coordinates of the property. |  |
| `location.latitude` | number | Latitude in decimal degrees. | `47.894325` |
| `location.longitude` | number | Longitude in decimal degrees. | `20.358471` |
| `distanceKm` | number | Distance from the searched place in km. Only for nearby listings outside that place, otherwise null. | `8` |
| `reviewScore` | number | Average guest score, up to 10. Null when there is no score. | `9.1` |
| `reviewCount` | integer | Number of guest reviews. | `3986` |
| `roomName` | string | Name of the offered room, in Hungarian. | `Tetőtéri Deluxe kétágyas szoba` |
| `roomDetails` | string | Size and beds of the offered room, in Hungarian. | `Szoba • 1 hálószoba • 1 fürdőszoba • 21 m² • 2 szimpla ágy` |
| `boardType` | string | Meal plan of the offer, with the same values as the boardTypes input, e.g. breakfast or half_board. | `half_board` |
| `amenities` | array | Main amenities shown for the property. | `Wellness services` |
| `totalPrice` | number | Price of the whole stay for all rooms and guests, taxes included. Null when sold out. | `188913` |
| `pricePerNight` | number | Total price divided by the number of nights. Null when sold out. | `62971` |
| `originalTotalPrice` | number | Total price before the discount. Null when no original price is shown. | `221457` |
| `discountPercent` | number | Discount in percent. Null when no discount is shown. | `14` |
| `priceCurrency` | string | Currency of the prices, e.g. HUF. Null when sold out. | `HUF` |
| `hasMemberPrice` | boolean | True when members can get a lower price. | `true` |
| `freeCancellation` | boolean | True when the offer can be cancelled free of charge. Null when not shown or sold out. | `true` |
| `freeCancellationUntil` | string | Last day of free cancellation, YYYY-MM-DD. | `2027-03-18` |
| `acceptsSzepCard` | boolean | True when you can pay with a Hungarian SZÉP card. Null when not shown or sold out. | `true` |
| `isSoldOut` | boolean | True when there is no free room for your dates. | `false` |
| `isPromoted` | boolean | True for promoted listings. | `true` |
| `isLoyaltyPartner` | boolean | True when the property is in the Szallas.hu loyalty program. | `true` |
| `partnerSource` | string | Where the offer comes from, e.g. Szallas.hu or Novasol. | `Szallas.hu` |
| `searchPosition` | integer | Position of the property in the results of this run, starting at 1. | `1` |
| `checkIn` | string | Check-in date of the search, YYYY-MM-DD. | `2027-03-26` |
| `checkOut` | string | Check-out date of the search, YYYY-MM-DD. | `2027-03-29` |
| `nights` | integer | Number of nights. | `3` |
| `rooms` | integer | Number of rooms searched. | `1` |
| `adults` | integer | Number of adults searched. | `2` |
| `childrenAges` | array | Ages of the children searched. |  |
| `searchUrl` | string | Szallas.hu results page the property was found on. | `https://szallas.hu/eger/hotelek;panziok?checkin=2027-03-26&c…` |
| `scrapedAt` | string | Time of scraping, ISO 8601 in UTC. | `2026-12-23T23:08:22Z` |
