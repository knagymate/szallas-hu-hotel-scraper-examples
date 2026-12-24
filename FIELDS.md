# Output fields of the Szallas.hu Hotel Scraper

All output fields of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Values that Szallas.hu does not show are empty, and so are the prices of sold-out properties.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | integer | ID of the property on Szallas.hu. | `458637` |
| `name` | string | Name of the property. | `Hotel Villa Völgy Eger` |
| `url` | string | Link to the property with your dates. | `https://szallas.hu/hotel-villa-volgy-eger?adults=2&checkin=2…` |
| `propertyType` | string | Type as in the input, for example hotel or apartment. | `hotel` |
| `starRating` | integer | Official star rating. | `4` |
| `isSuperior` | boolean | Superior hotel grade. | `false` |
| `image` | string | Main photo. | `https://i.wpimg.pl/500x500/wphcdn.cloud/direv/media/hotels/4…` |
| `images` | array | Photo gallery if includeAllPhotos is on, otherwise the main photo. | `https://i.wpimg.pl/500x500/wphcdn.cloud/direv/media/hotels/4…` |
| `photoCount` | integer | Number of photos. | `5` |
| `address` | object | Country, city and location text. |  |
| `address.country` | string | Country in English. | `Hungary` |
| `address.city` | string | City or town. | `Eger` |
| `address.locationText` | string | Location as shown in the listing. | `Eger` |
| `location` | object | GPS coordinates. |  |
| `location.latitude` | number | GPS latitude. | `47.894325` |
| `location.longitude` | number | GPS longitude. | `20.358471` |
| `distanceKm` | number | Distance in km, only for nearby listings. | `8` |
| `reviewScore` | number | Guest score up to 10. | `9.1` |
| `reviewCount` | integer | Number of reviews. | `3986` |
| `roomName` | string | Offered room, in Hungarian. | `Tetőtéri Deluxe kétágyas szoba` |
| `roomDetails` | string | Size and beds of the room, in Hungarian. | `Szoba • 1 hálószoba • 1 fürdőszoba • 21 m² • 2 szimpla ágy` |
| `boardType` | string | Meal plan as in the input. | `half_board` |
| `amenities` | array | Key amenities. | `Wellness services` |
| `totalPrice` | number | Price of the whole stay for all rooms and guests, with taxes. | `188913` |
| `pricePerNight` | number | Price per night for all rooms and guests, with taxes. | `62971` |
| `originalTotalPrice` | number | Crossed-out total price. | `221457` |
| `discountPercent` | number | Discount in percent. | `14` |
| `priceCurrency` | string | Currency of the prices. | `HUF` |
| `hasMemberPrice` | boolean | Members can get a lower price. | `true` |
| `freeCancellation` | boolean | Free cancellation. | `true` |
| `freeCancellationUntil` | string | Last day of free cancellation. | `2027-03-18` |
| `acceptsSzepCard` | boolean | Payment by SZÉP card. | `true` |
| `isSoldOut` | boolean | No free room for your search. | `false` |
| `isPromoted` | boolean | Promoted listing. | `true` |
| `isLoyaltyPartner` | boolean | Loyalty program member. | `true` |
| `partnerSource` | string | Source of the listing. | `Szallas.hu` |
| `searchPosition` | integer | Rank in the search results. | `1` |
| `checkIn` | string | Searched check-in date. | `2027-03-26` |
| `checkOut` | string | Searched check-out date. | `2027-03-29` |
| `nights` | integer | Number of nights. | `3` |
| `rooms` | integer | Searched number of rooms. | `1` |
| `adults` | integer | Searched number of adults. | `2` |
| `childrenAges` | array | Ages of the children in the search. |  |
| `searchUrl` | string | Results page. | `https://szallas.hu/eger/hotelek;panziok?checkin=2027-03-26&c…` |
| `scrapedAt` | string | Time of scraping, ISO 8601 UTC. | `2026-12-23T23:08:22Z` |
