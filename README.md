<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vinted-scraper"><img src="images/banner.png" alt="Vinted Scraper API by Piloterr – scrape Vinted data as JSON" width="100%"></a>
</p>

# Vinted Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Vinted Scraper API** lets you extract public data from Vinted as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Vinted Item API** — Get a Vinted second-hand listing from its URL or item ID: title, description, price, brand, category, colour and photos for resale analysis.
- **Vinted Search API** — Search Vinted, the second-hand marketplace, by keyword or catalog URL and get listings with price, size, condition and photo for resale monitoring.
- **Vinted User Info API** — Get a public Vinted seller profile from its URL or user ID: login, feedback score, followers, item counts and professional shop status.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Vinted Item API](#vinted-item-api) | `/v2/vinted/item` | 100 | Get a Vinted second-hand listing from its URL or item ID |
| [Vinted Search API](#vinted-search-api) | `/v2/vinted/search` | 100 | Search Vinted, the second-hand marketplace, by keyword or catalog URL and get listings with price, size, condition and photo for resale monitoring. |
| [Vinted User Info API](#vinted-user-info-api) | `/v2/vinted/user/info` | 100 | Get a public Vinted seller profile from its URL or user ID |

## Table of contents

- [How it works](#how-it-works)
- [Vinted Item API](#vinted-item-api)
- [Vinted Search API](#vinted-search-api)
- [Vinted User Info API](#vinted-user-info-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Vinted Item API

Get a Vinted second-hand listing from its URL or item ID: title, description, price, brand, category, colour and photos for resale analysis.

`GET | POST https://api.piloterr.com/v2/vinted/item` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Vinted item URL or numeric item ID. The domain is read from the URL; with a bare ID the main Vinted domains are tried. |
| `region` | string | — | Accepted but not currently applied. To target a domain, pass the full item URL as query. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vinted/item",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.vinted.fr/items/11248865363-blouson-vintage-motif-chevrons",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VintedItem = {
  id?: number;
  url?: string;
  color?: string;
  price?: {
    amount?: string;
    currency_code?: string;
  };
  title?: string;
  photos?: {
    url?: string;
  }[];
  category?: string;
  brand_title?: string;
  description?: string;
};

const params = new URLSearchParams({
  "query": "https://www.vinted.fr/items/11248865363-blouson-vintage-motif-chevrons",
});

const response = await fetch(`https://api.piloterr.com/v2/vinted/item?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VintedItem;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vinted/item
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.vinted.fr/items/11248865363-blouson-vintage-motif-chevrons"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 11248865363,
  "url": "https://www.vinted.fr/items/11248865363-blouson-vintage-motif-chevrons",
  "color": "Grey",
  "price": {
    "amount": "39",
    "currency_code": "EUR"
  },
  "title": "Blouson vintage motif chevrons",
  "photos": [
    {
      "url": "https://images1.vinted.net/t/01_025f5_Rjcm2i5TxMiheTR2eQHuzqEX/f800/efa42325.webp?s=21cc421c536f3a494a0718f657997ebb0c149805"
    }
  ],
  "category": "Women Bomber jackets",
  "brand_title": "Vintage",
  "description": "✨REMISES SUR LOT  à demander en MP✨ \nINSTAGRAM : @nawakshopmontalivet \nC'est une pièce vintage en laine mixée acrylique.\nBien chaud.\nMESU…"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | Vinted item ID. |
| `url` | string | Canonical URL of the listing. |
| `color` | string | Colour of the item. |
| `price` | object | Asking price with amount and currency_code. |
| `price.amount` | string |  |
| `price.currency_code` | string |  |
| `title` | string | Listing title. |
| `photos[]` | object[] | Listing photos, each with its url. |
| `photos[].url` | string |  |
| `category` | string | Vinted category of the item. |
| `brand_title` | string | Brand name shown on the listing. |
| `description` | string | Text written by the seller. |

## Vinted Search API

Search Vinted, the second-hand marketplace, by keyword or catalog URL and get listings with price, size, condition and photo for resale monitoring.

`GET | POST https://api.piloterr.com/v2/vinted/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Search keyword or full Vinted catalog URL. A keyword is searched on vinted.fr; a URL keeps its domain and filters. |
| `page` | number | — | Page number, 1 by default. |
| `per_page` | number | — | Number of results per page, 24 by default. |
| `order` | string | — | Sort order: newest_first, relevance, price_low_to_high or price_high_to_low. |
| `region` | string | — | Accepted but not currently applied. To target another Vinted domain, pass a catalog URL of that domain as query. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vinted/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "nike",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VintedSearch = {
  results?: {
    id?: number;
    url?: string;
    path?: string;
    photo?: {
      url?: string;
    };
    price?: {
      amount?: string;
      currency_code?: string;
    };
    title?: string;
    status?: string;
    size_title?: string;
  }[];
  pagination?: {
    next?: number;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "nike",
});

const response = await fetch(`https://api.piloterr.com/v2/vinted/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VintedSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vinted/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "nike"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 11343927211,
      "url": "https://www.vinted.fr/items/11343927211-basket-nike",
      "path": "/items/11343927211-basket-nike",
      "photo": {
        "url": "https://images1.vinted.net/t/06_01fad_xV4jHMoKbiEBMtMmF3zfqkFx/310x430/0c825dab.webp?s=422761fda089fd5594adcf207bd3603f341d773f"
      },
      "price": {
        "amount": "€4.00",
        "currency_code": "EUR"
      },
      "title": "Nike",
      "status": "Good",
      "size_title": "37"
    },
    {
      "id": 11343249004,
      "url": "https://www.vinted.fr/items/11343249004-nike-dri-fit-stoffhose",
      "path": "/items/11343249004-nike-dri-fit-stoffhose",
      "photo": {
        "url": "https://images1.vinted.net/t/05_01e05_2tjvNTN8vBjAvfazD6DFwGpP/310x430/fcdccdae.webp?s=140282b779dae6792706939997cd41334355a09a"
      },
      "price": {
        "amount": "€15.00",
        "currency_code": "EUR"
      },
      "title": "Nike",
      "status": "New without tags",
      "size_title": "S"
    }
  ],
  "pagination": {
    "next": 2,
    "page": 1,
    "per_page": 96,
    "total_pages": 6,
    "total_results": 500
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings of the page, each with id, url, path, title, size_title, status (item condition), price (amount and currency_code) and photo (url). |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].path` | string |  |
| `results[].photo` | object |  |
| `results[].price` | object |  |
| `results[].title` | string |  |
| `results[].status` | string |  |
| `results[].size_title` | string |  |
| `pagination` | object | Current page, per_page, total_results, total_pages and next page number. |
| `pagination.next` | integer |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Vinted User Info API

Get a public Vinted seller profile from its URL or user ID: login, feedback score, followers, item counts and professional shop status.

`GET | POST https://api.piloterr.com/v2/vinted/user/info` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Vinted member profile URL or numeric user ID. The domain is read from the URL; a bare ID is looked up on vinted.fr. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vinted/user/info",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.vinted.fr/member/123456789-username",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VintedUserInfo = {
  id?: number;
  city?: string;
  path?: string;
  about?: string;
  email?: unknown;
  login?: string;
  photo?: {
    id?: number;
    url?: string;
    extra?: Record<string, unknown>;
    width?: number;
    height?: number;
    is_hidden?: boolean;
    temp_uuid?: unknown;
    thumbnails?: {
      url?: string;
      type?: string;
      width?: number;
      height?: number;
      original_size?: unknown;
    }[];
    orientation?: unknown;
    full_size_url?: string;
    is_suspicious?: boolean;
    dominant_color?: string;
    high_resolution?: {
      id?: string;
      timestamp?: number;
      orientation?: unknown;
    };
    dominant_color_opaque?: string;
  };
  locale?: string;
  anon_id?: string;
  city_id?: number;
  birthday?: unknown;
  business?: boolean;
  contacts?: Record<string, unknown>;
  currency?: string;
  is_hated?: boolean;
  hates_you?: boolean;
  is_online?: boolean;
  moderator?: boolean;
  real_name?: unknown;
  can_bundle?: boolean;
  can_follow?: boolean;
  country_id?: number;
  fundraiser?: {
    id?: unknown;
    active?: boolean;
    currency?: string;
    percentage?: number;
    feature_disabled?: boolean;
  };
  is_deleted?: boolean;
  item_count?: number;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.vinted.fr/member/123456789-username",
});

const response = await fetch(`https://api.piloterr.com/v2/vinted/user/info?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VintedUserInfo;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vinted/user/info
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.vinted.fr/member/123456789-username"}
```
</details>

### Output example

Response shape with placeholder values — field names follow the API reference.

```json
{
  "id": 0,
  "city": "example",
  "path": "example",
  "about": "example",
  "email": "example",
  "login": "example",
  "photo": {
    "id": 0,
    "url": "example",
    "extra": {},
    "width": 0,
    "height": 0,
    "is_hidden": false,
    "temp_uuid": "example",
    "thumbnails": [
      {}
    ],
    "orientation": "example",
    "full_size_url": "example",
    "is_suspicious": false,
    "dominant_color": "example",
    "high_resolution": {
      "id": "example",
      "timestamp": 0,
      "orientation": "example"
    },
    "dominant_color_opaque": "example"
  },
  "locale": "example",
  "anon_id": "example",
  "city_id": 0,
  "birthday": "example",
  "business": false,
  "contacts": {},
  "currency": "example",
  "is_hated": false,
  "hates_you": false,
  "is_online": false,
  "moderator": false,
  "real_name": "example",
  "can_bundle": false
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | Vinted user ID. |
| `city` | string | City if the member shows it. |
| `path` | string | Profile path, may be empty. |
| `about` | string | Profile text written by the member. |
| `email` | null | Account email, null on public profiles. |
| `login` | string | Public username. |
| `photo` | object | Profile picture with size variants. |
| `photo.id` | integer |  |
| `photo.url` | string |  |
| `photo.extra` | object |  |
| `photo.width` | integer |  |
| `photo.height` | integer |  |
| `photo.is_hidden` | boolean |  |
| `photo.temp_uuid` | null |  |
| `photo.thumbnails[]` | object[] |  |
| `photo.orientation` | null |  |
| `photo.full_size_url` | string |  |
| `photo.is_suspicious` | boolean |  |
| `photo.dominant_color` | string |  |
| `photo.high_resolution` | object |  |
| `photo.dominant_color_opaque` | string |  |
| `locale` | string | Language of the account. |
| `anon_id` | string | Anonymous identifier of the account. |
| `city_id` | number | Vinted city identifier or null. |
| `birthday` | null | Birth date, null on public profiles. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Item | Search | User Info |
|---|---|---|---|
| cURL (Bash) | [`item`](examples/curl/item.sh) | [`search`](examples/curl/search.sh) | [`user-info`](examples/curl/user_info.sh) |
| PHP | [`item`](examples/php/item.php) | [`search`](examples/php/search.php) | [`user-info`](examples/php/user_info.php) |
| C# | [`item`](examples/csharp/Item.cs) | [`search`](examples/csharp/Search.cs) | [`user-info`](examples/csharp/UserInfo.cs) |
| Go | [`item`](examples/go/item.go) | [`search`](examples/go/search.go) | [`user-info`](examples/go/user_info.go) |
| Java | [`item`](examples/java/ItemExample.java) | [`search`](examples/java/SearchExample.java) | [`user-info`](examples/java/UserInfoExample.java) |
| Ruby | [`item`](examples/ruby/item.rb) | [`search`](examples/ruby/search.rb) | [`user-info`](examples/ruby/user_info.rb) |
| Node.js | [`item`](examples/nodejs/item.mjs) | [`search`](examples/nodejs/search.mjs) | [`user-info`](examples/nodejs/user_info.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Vinted plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Vinted?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/vinted/item` **100**, `/v2/vinted/search` **100**, `/v2/vinted/user/info` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper) for plans.

### What data does the Vinted API return?

Each endpoint returns structured JSON: **Vinted Item** — `id`, `url`, `color`, `price`, `price.amount`, `price.currency_code`; **Vinted Search** — `results[]`, `results[].id`, `results[].url`, `results[].path`, `results[].photo`, `results[].price`; **Vinted User Info** — `id`, `city`, `path`, `about`, `email`, `login`.

### How do I paginate Vinted results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vinted-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vinted-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vinted-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Vinted is a trademark of its respective owner. This repository is not affiliated with or endorsed by Vinted. Examples are released under the MIT license.</sub>
