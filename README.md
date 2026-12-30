<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=elcorteingles-scraper"><img src="images/banner.png" alt="El Corte Inglés Scraper API by Piloterr – scrape El Corte Inglés data as JSON" width="100%"></a>
</p>

# El Corte Inglés Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr El Corte Inglés Scraper API** lets you extract public data from El Corte Inglés as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **El Corte Inglés Product API** — Read one El Corte Inglés product from its URL or id: price, discount, stock, brand, category, images and barcode, to track prices or fill a catalogue.
- **El Corte Inglés Search API** — El Corte Inglés search API: search elcorteingles.es by keyword or URL and get titles, prices, brands, images and pagination.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [El Corte Inglés Product API](#el-corte-inglés-product-api) | `/v2/elcorteingles/product` | 300 | Read one El Corte Inglés product from its URL or id |
| [El Corte Inglés Search API](#el-corte-inglés-search-api) | `/v2/elcorteingles/search` | 300 | El Corte Inglés search API |

## Table of contents

- [How it works](#how-it-works)
- [El Corte Inglés Product API](#el-corte-inglés-product-api)
- [El Corte Inglés Search API](#el-corte-inglés-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## El Corte Inglés Product API

Read one El Corte Inglés product from its URL or id: price, discount, stock, brand, category, images and barcode, to track prices or fill a catalogue.

`GET | POST https://api.piloterr.com/v2/elcorteingles/product` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a product page on El Corte Inglés, or its product id, which starts with A or MP_. |
| `return_page_source` | boolean | — | When true, the answer is the raw HTML of the page in a result field instead of the parsed product. Default: false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/elcorteingles/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.elcorteingles.es/libros/A200910175-el-mundo-marino-nivel-3-tapa-blanda/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ElCorteInglsProduct = {
  sku?: string;
  url?: string;
  gtin?: string;
  brand?: string;
  color?: string;
  price?: number;
  title?: string;
  images?: string[];
  seller?: string;
  category?: string;
  currency?: string;
  in_stock?: boolean;
  image_url?: string;
  reference?: string;
  product_id?: string;
  description?: unknown;
  availability?: string;
  old_price?: number;
  discount_percentage?: number;
};

const params = new URLSearchParams({
  "query": "https://www.elcorteingles.es/libros/A200910175-el-mundo-marino-nivel-3-tapa-blanda/",
});

const response = await fetch(`https://api.piloterr.com/v2/elcorteingles/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ElCorteInglsProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/elcorteingles/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.elcorteingles.es/libros/A200910175-el-mundo-marino-nivel-3-tapa-blanda/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "001025505053840",
  "url": "https://www.elcorteingles.es/libros/A200910175-el-mundo-marino-nivel-3-tapa-blanda/",
  "gtin": "9788414345641",
  "brand": "ANAYA",
  "color": "default",
  "price": 27.3,
  "title": "EL MUNDO MARINO. NIVEL 3  (Tapa blanda)",
  "images": [
    "https://dam.elcorteingles.es/producto/www-001025505053840-00.jpg"
  ],
  "seller": "example",
  "category": "Libros > Libros de Texto > Infantil 5 años",
  "currency": "EUR",
  "in_stock": true,
  "image_url": "https://dam.elcorteingles.es/producto/www-001025505053840-00.jpg",
  "reference": "001025505053840",
  "product_id": "A200910175",
  "description": null,
  "availability": "in_stock"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | Store stock-keeping code. |
| `url` | string | URL of the product page. |
| `gtin` | string | Barcode number (EAN) of the variant. |
| `brand` | string | Brand, or publisher for books. |
| `color` | string | Color of the variant shown. |
| `price` | number | Current price. |
| `title` | string | Product title as shown on the page. |
| `images` | string[] | URLs of the product images. |
| `seller` | string | Seller of the offer, such as El Corte Inglés. |
| `category` | string | Category path, levels separated by the > sign. |
| `currency` | string | Currency of the price, such as EUR. |
| `in_stock` | boolean | Whether the product can be added to the basket. |
| `image_url` | string | URL of the main image. |
| `reference` | string | Reference number printed on the product page. |
| `product_id` | string | El Corte Inglés product id. |
| `description` | null | Product description, null when the page only has a generic sales sentence. |
| `availability` | string | Stock label: in_stock or out_of_stock. |
| `old_price` | number | Price before the discount, present only when the product is discounted. |
| `discount_percentage` | number | Discount in percent, present only when the product is discounted. |

## El Corte Inglés Search API

El Corte Inglés search API: search elcorteingles.es by keyword or URL and get titles, prices, brands, images and pagination.

`GET | POST https://api.piloterr.com/v2/elcorteingles/search` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Search keyword, or full El Corte Inglés search URL (path containing /search-nwx/ with an s parameter). |
| `page` | number | — | 1-based page number. Overrides the page number in the URL. Default: the URL page, else 1. |
| `return_page_source` | boolean | — | When true, returns the raw HTML in a result field instead of parsed JSON. Default: false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/elcorteingles/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "marino",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ElCorteInglsSearch = {
  results?: {
    url?: string;
    brand?: string;
    price?: number;
    title?: string;
    currency?: string;
    image_url?: string;
    old_price?: number;
    product_id?: string;
    discount_percentage?: number;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "marino",
});

const response = await fetch(`https://api.piloterr.com/v2/elcorteingles/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ElCorteInglsSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/elcorteingles/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "marino"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.elcorteingles.es/libros/A200910175-el-mundo-marino-nivel-3-tapa-blanda/",
      "brand": "VARIOS AUTORES",
      "price": 25.93,
      "title": "EL MUNDO MARINO. NIVEL 3  (Tapa blanda)",
      "currency": "EUR",
      "image_url": "https://dam.elcorteingles.es/producto/www-001025505053840-00.jpg",
      "old_price": 27.3,
      "product_id": "A200910175",
      "discount_percentage": 5
    },
    {
      "url": "https://www.elcorteingles.es/libros/A200910168-el-mundo-marino-nivel-1-tapa-blanda/",
      "brand": "VARIOS AUTORES",
      "price": 25.93,
      "title": "EL MUNDO MARINO. NIVEL 1  (Tapa blanda)",
      "currency": "EUR",
      "image_url": "https://dam.elcorteingles.es/producto/www-001025505053774-00.jpg",
      "old_price": 27.3,
      "product_id": "A200910168",
      "discount_percentage": 5
    }
  ],
  "pagination": {
    "next": "https://www.elcorteingles.es/search-nwx/2/?s=marino&stype=text_box",
    "page": 1,
    "per_page": 12,
    "total_pages": 1314,
    "total_results": 15761
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Products of the page: product_id, title, url, image_url, price and currency; old_price, discount_percentage, brand, color and images when the site shows them. |
| `results[].url` | string |  |
| `results[].brand` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].image_url` | string |  |
| `results[].old_price` | number |  |
| `results[].product_id` | string |  |
| `results[].discount_percentage` | integer |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — El Corte Inglés plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape El Corte Inglés?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/elcorteingles/product` **300**, `/v2/elcorteingles/search` **300**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper) for plans.

### What data does the El Corte Inglés API return?

Each endpoint returns structured JSON: **El Corte Inglés Product** — `sku`, `url`, `gtin`, `brand`, `color`, `price`; **El Corte Inglés Search** — `results[]`, `results[].url`, `results[].brand`, `results[].price`, `results[].title`, `results[].currency`.

### How do I paginate El Corte Inglés results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=elcorteingles-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=elcorteingles-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=elcorteingles-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>El Corte Inglés is a trademark of its respective owner. This repository is not affiliated with or endorsed by El Corte Inglés. Examples are released under the MIT license.</sub>
