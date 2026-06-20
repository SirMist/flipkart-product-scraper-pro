[Flipkart Product Scraper Pro](https://apify.com/codingfrontend/flipkart-product-scraper-pro?fpr=data)

Professional Flipkart product scraper using internal API for comprehensive product data extraction with maximum data coverage.

## Features

- **API-Based Scraping**: Uses Flipkart's internal API for faster and more reliable data extraction
- **Comprehensive Data**: Extracts all available product information including specifications, highlights, offers
- **Multiple Input Modes**: Support for search query, product URLs, search URL, and category URL
- **Delivery Check**: Check delivery availability for any pincode
- **Anti-Detection**: Built-in proxy support and realistic request headers

## Data Extracted

### Product Details

- Product ID, Listing ID
- Title, Brand, Subtitle
- Price, Original Price (MRP), Discount
- Rating, Rating Count, Review Count
- All Specifications (detailed specs)
- Product Highlights
- All Product Images
- Seller Information
- Offers and Deals
- Delivery Information
- Category Information

## Input Configuration

### Modes

| Mode | Description |
| --- | --- |
| `search` | Search for products using a keyword |
| `productUrl` | Scrape specific product URLs |
| `searchUrl` | Use a pre-built Flipkart search URL |
| `categoryUrl` | Scrape products from a category page |

### Example Inputs

#### Search Mode

```
{
    "mode": "search",
    "searchQuery": "iphone 15",
    "maxItems": 50,
    "pincode": 110001
}
```

#### Product URLs Mode

```
{
    "mode": "productUrl",
    "productUrls": [
        "https://www.flipkart.com/apple-iphone-15-black-128-gb/p/itm...",
        "https://www.flipkart.com/samsung-galaxy-s23/p/itm..."
    ],
    "maxItems": 10
}
```

#### Search URL Mode

```
{
    "mode": "searchUrl",
    "searchUrl": "https://www.flipkart.com/search?q=laptop&sort=popularity",
    "maxItems": 100
}
```

## Output Example

```
{
    "type": "product",
    "productId": "MOBGTAGPTB3VS24W",
    "listingId": "LSTMOBGTAGPTB3VS24WCTBCFM",
    "title": "Apple iPhone 15 (Black, 128 GB)",
    "brand": "Apple",
    "price": 54900,
    "originalPrice": 59900,
    "discount": "8% off",
    "currency": "INR",
    "rating": 4.6,
    "ratingCount": 271335,
    "reviewCount": 9480,
    "highlights": [
        "128 GB ROM",
        "15.49 cm (6.1 inch) Super Retina XDR Display",
        "48MP + 12MP | 12MP Front Camera",
        "A16 Bionic Chip, 6 Core Processor"
    ],
    "specifications": [
        {"key": "RAM", "value": "6 GB"},
        {"key": "Display Size", "value": "15.49 cm (6.1 inch)"},
        {"key": "Primary Camera", "value": "48MP + 12MP"}
    ],
    "images": [
        "https://rukminim2.flixcart.com/image/312/312/...",
        "https://rukminim2.flixcart.com/image/312/312/..."
    ],
    "seller": {
        "name": "RetailNet",
        "rating": 4.8
    },
    "delivery": {
        "available": true,
        "date": "Delivery by 2 days",
        "charge": "Free"
    },
    "offers": [
        {"type": "Bank Offer", "text": "10% off on HDFC Bank Credit Card"}
    ],
    "url": "https://www.flipkart.com/apple-iphone-15-black-128-gb/p/...",
    "scrapedAt": "2026-01-25T10:00:00.000Z",
    "success": true
}
```

## Advantages Over Regular Scraper

1. **Faster**: API calls are faster than browser-based scraping
2. **More Data**: Access to all product data including hidden specifications
3. **More Reliable**: Less prone to layout changes since using structured API
4. **Lower Resources**: No browser needed, runs with minimal memory

## Running Locally

```
npm install
npm start
```

## Deployment

```
$apify push
```

## Notes

- API endpoints may change - check for updates if scraping fails
- Use Indian proxies for best results
- Respect rate limits to avoid being blocked