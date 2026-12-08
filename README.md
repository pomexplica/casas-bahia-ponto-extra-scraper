# Casas Bahia, Ponto & Extra Scraper - Prices, Coupons, Cart

Casas Bahia, Ponto and Extra without login: keyword or photo search with card, Pix and coupon prices in all three stores, product pages with installments, the same product for less, live coupon codes with eligible products, and a cart saver picking the cheapest store per item.

**[Run it on Apify](https://apify.com/pomlabs/casas-bahia-ponto-extra-scraper?utm_source=github&utm_medium=readme&utm_campaign=casas-bahia-ponto-extra-scraper)**: no install, free credit on a new Apify account.

Read **Casas Bahia**, **Ponto** (Pontofrio) and **Extra** without any login. The three stores share one catalog, so every product comes back with its price in each store side by side: the card price, the **Pix price**, the **price with the coupon code** of that store, the installments and which store is the cheapest right now.

## What it does

| Mode | Give | Get |
|---|---|---|
| `search` | a keyword | products with title, brand, rating, image and the price in each store (card, Pix, with coupon), the coupon code and the cheapest store; sort by relevance, best selling or price |
| `image` | a product photo | the product recognized by AI and the same search |
| `product` | a product link or number | card, Pix and coupon price, list price, installments and seller in Casas Bahia, Ponto and Extra, the coupon codes of each store with percent and validity, and an add-to-cart link in the cheapest store |
| `cheaper` | a product link or number | the same product in the three stores and other listings of the same product that cost less, checked title by title |
| `cart` | several product links or numbers (` x2` for quantity) | for each item: the cheapest store and option, the best seller and the best rated of the same product, the coupon code; the card total, the best total, the saving and one add-to-cart link per item |
| `coupons` | the stores | coupon codes running now in each store with the percent range, the end date and eligible products with the price after the coupon |

## Example input

```json
{"mode": "product", "queries": ["https://www.casasbahia.com.br/fritadeira-eletrica-air-fryer-oven-philco-paf15a-15l-redstone-preta-inox/p/55071527"]}
```

## Example output (product)

```json
{"type": "product", "sku": "55071527", "title": "Fritadeira Elétrica Air Fryer Oven Philco PAF15A 15L Redstone Preta/Inox",
 "cheapestStore": "Ponto", "price": 576.67, "pixPrice": 519.0, "priceWithCoupon": 547.84, "couponCode": "PRESENTE", "bestPrice": 519.0, "bestPriceHow": "pix",
 "stores": {"casasbahia": {"price": 584.44, "pixPrice": 526.0, "couponCode": "NATAL", "priceWithCoupon": 555.22},
            "pontofrio": {"price": 576.67, "pixPrice": 519.0, "couponCode": "PRESENTE", "priceWithCoupon": 547.84},
            "extra": {"price": 576.67, "pixPrice": 519.0}},
 "addToCartUrl": "https://carrinho.pontofrio.com.br/Servicos/55071527/16/1?origem=PD"}
```

## Notes

- Prices are in reais (R$), as the store shows them to a visitor without login.
- Coupon codes and percents are the ones each store shows on the product; the code is typed at the payment step of the store checkout. `priceWithCoupon` is the card price minus the coupon percent.
- The add-to-cart link puts the item in the visitor's own cart in the store; nothing is bought.
- Keywords and product titles are in Portuguese.

## Pricing

Pay per event: each product, cheaper, cart, coupon or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~casas-bahia-ponto-extra-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["air fryer"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/casas-bahia-ponto-extra-scraper").call(run_input={"queries": ["air fryer"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add casas-bahia-ponto-extra-scraper "https://mcp.apify.com?tools=pomlabs/casas-bahia-ponto-extra-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=casas-bahia-ponto-extra-scraper)
