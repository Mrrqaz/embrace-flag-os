# Product Controller Directive

## Objective
Rapidly generate, optimize, and sync product listings across Etsy and Shopify for Embrace Flag's cultural heritage product catalog.

---

## Inputs Required

### 1. Product Specifications
- **Location**: `/data/product-specs/`
- **Format**: JSON files with product details
- **Required Fields**:
  - `product_type` (e.g., "bracelet", "necklace", "jersey", "hoodie")
  - `country` or `region` (e.g., "Brazil", "Nigeria", "Caribbean")
  - `base_price` (USD)
  - `materials` (array)
  - `dimensions` (string)
  - `weight` (string)
  - `sku_pattern` (string template)
  - `variants` (colors, sizes, etc.)

### 2. Brand Guidelines
- **Location**: `/templates/brand.json`
- **Contains**: Tone of voice, messaging, target audience, value proposition

### 3. Listing Template
- **Location**: `/templates/product_listing.md`
- **Contains**: Title structure, description format, tags strategy

### 4. Inventory Data
- **Location**: `/data/inventory/stock_levels.json`
- **Contains**: Current stock counts per SKU

---

## Process

### Step 1: Load Product Specifications
1. Read product specs from `/data/product-specs/[product].json`
2. Parse variants (e.g., 40 country variants for bracelets)
3. Validate required fields are present

### Step 2: Generate SEO-Optimized Listings
For each product variant:

**Title Format** (Etsy - 140 char limit):
```
[Country] Beaded Bracelet | Heritage Pride Jewelry | Diaspora Gift | Cultural Identity
```

**Title Format** (Shopify - more flexible):
```
Embrace Your Roots: [Country] Heritage Beaded Bracelet – Diaspora Pride Collection
```

**Description Structure**:
1. **Opening Hook** (emotional connection)
   - "Carry your heritage wherever you go..."
   - "Celebrate your [Country] roots with pride..."

2. **Product Details**
   - Materials: High-quality glass beads, durable elastic cord
   - Design: [Country] flag colors in traditional beadwork pattern
   - Fit: One size fits most (adjustable)
   - Packaging: Includes heritage story card

3. **Cultural Significance**
   - Brief history of [Country] diaspora
   - Why representation matters
   - Perfect for: Diaspora community, heritage celebrations, cultural events

4. **Digital Add-On Upsell**
   - "Upgrade to Premium: Includes personalized Diaspora Journey Map"
   - "Add Heritage Heraldry: Discover your surname's origins"

5. **Social Proof**
   - "Join thousands celebrating their roots"
   - "Featured on [social proof if available]"

**Tags Strategy** (Etsy - 13 tags max):
- Primary: `[country] bracelet`, `heritage jewelry`, `diaspora gift`
- Secondary: `cultural pride`, `flag bracelet`, `ethnic jewelry`
- Long-tail: `[country] pride`, `african diaspora`, `caribbean jewelry`
- Seasonal: `[country] independence day`, `cultural heritage month`

### Step 3: Generate Product Images (AI)
If `/executions/flux_image_generator.py` is available:
1. Generate product mockup with country flag colors
2. Create lifestyle images (person wearing bracelet)
3. Generate social media assets (1080x1080 for Instagram)
4. Save to `/outputs/images/[SKU]/`

### Step 4: Pricing Strategy
Apply pricing rules:
1. **Base Price**: From product spec (e.g., $12.99)
2. **Velvet Tax** (Premium Packaging): +$3.00
   - Includes velvet pouch
   - Includes A6 "Diaspora Passport" heritage card
3. **Bundle Pricing**:
   - 2 bracelets: 10% off
   - 3 bracelets: 15% off
   - Family Pack (5): 20% off
4. **Digital Add-Ons**:
   - Diaspora Journey Map: +$4.99
   - Heritage Heraldry Crest: +$7.99
   - Roots & Fixtures Calendar: +$2.99

### Step 5: Generate Listing Files
Output format per platform:

**Etsy Output** (`/outputs/etsy-listings/[SKU]_etsy_YYYY-MM-DD.json`):
```json
{
  "title": "...",
  "description": "...",
  "price": 12.99,
  "quantity": 50,
  "tags": ["...", "..."],
  "materials": ["glass beads", "elastic cord"],
  "shipping_profile_id": "...",
  "taxonomy_id": 1234,
  "images": ["/outputs/images/BR-BRC-001/image1.jpg", "..."],
  "variations": [
    {"name": "Velvet Packaging", "options": ["Standard", "Premium (+$3)"]},
    {"name": "Digital Add-On", "options": ["None", "Journey Map (+$4.99)", "Heritage Crest (+$7.99)"]}
  ]
}
```

**Shopify Output** (`/outputs/shopify-products/[SKU]_shopify_YYYY-MM-DD.json`):
```json
{
  "title": "...",
  "body_html": "...",
  "vendor": "Embrace Flag",
  "product_type": "Jewelry",
  "tags": ["diaspora", "brazil", "heritage"],
  "variants": [
    {
      "option1": "Standard",
      "price": "12.99",
      "sku": "BR-BRC-001",
      "inventory_quantity": 50
    },
    {
      "option1": "Premium",
      "price": "15.99",
      "sku": "BR-BRC-001-VLV",
      "inventory_quantity": 50
    }
  ],
  "images": [
    {"src": "https://..."},
    {"src": "https://..."}
  ]
}
```

### Step 6: Sync to Platforms
If API credentials available in `.env`:
1. Call `/executions/etsy_api_sync.py --create --file [path]`
2. Call `/executions/shopify_sync.py --create --file [path]`
3. Log sync results to `/outputs/analytics/sync_log_YYYY-MM-DD.json`

---

## Output Format

### Primary Outputs
- **Etsy Listings**: `/outputs/etsy-listings/[SKU]_etsy_YYYY-MM-DD.json`
- **Shopify Products**: `/outputs/shopify-products/[SKU]_shopify_YYYY-MM-DD.json`
- **Product Images**: `/outputs/images/[SKU]/image[1-5].jpg`
- **Sync Log**: `/outputs/analytics/sync_log_YYYY-MM-DD.json`

### File Naming Convention
- **SKU Pattern**: `[COUNTRY_CODE]-[PRODUCT_CODE]-[VARIANT]`
  - Example: `BR-BRC-001` (Brazil Bracelet, Variant 001)
  - Example: `NG-JSY-002` (Nigeria Jersey, Variant 002)

---

## Constraints

### Platform Limits
- **Etsy Title**: 140 characters max
- **Etsy Tags**: 13 tags, 20 characters each
- **Etsy Description**: 5000 characters max
- **Shopify Title**: 255 characters max (but keep concise)
- **Shopify Tags**: Comma-separated, no hard limit (but keep relevant)

### Brand Guidelines
- **Tone**: Empowering, inclusive, celebratory (not exploitative)
- **Avoid**: Stereotypes, political statements, religious imagery
- **Emphasis**: Personal identity, cultural pride, diaspora connection
- **Language**: Accessible (avoid jargon), emotional resonance

### SEO Requirements
- Include primary keyword in title (e.g., "Brazil Bracelet")
- Use long-tail keywords in description (e.g., "Brazilian heritage jewelry")
- Tags should cover: country, product type, use case, audience
- Alt text for images: Descriptive, includes country name

### Inventory Management
- Only create listings for products with `inventory > 0`
- Set quantity to `min(inventory, 100)` to avoid overselling
- Flag low stock (< 10 units) for reorder

---

## Tools & APIs

### Required
- **Etsy API v3**: Product creation, inventory sync
  - Credentials: `ETSY_API_KEY`, `ETSY_SHOP_ID` in `.env`
  - Rate limit: 10 requests/second
- **Shopify Storefront API**: Product creation
  - Credentials: `SHOPIFY_ACCESS_TOKEN`, `SHOPIFY_STORE_URL` in `.env`
  - Rate limit: 2 requests/second

### Optional (AI Enhancements)
- **Flux.1 / Ideogram API**: Product image generation
  - Prompt template: "Product photography of [country] flag colored beaded bracelet on white background, high quality, studio lighting"
- **Claude API**: Description rewriting for A/B testing
- **Mapbox API**: Generate Diaspora Journey Map (digital add-on)
- **NamSor API**: Generate Heritage Heraldry crest (digital add-on)

### Execution Scripts
- `/executions/etsy_api_sync.py` - Etsy CRUD operations
- `/executions/shopify_sync.py` - Shopify CRUD operations
- `/executions/flux_image_generator.py` - AI product images
- `/executions/requirements.txt` - Python dependencies

---

## Validation Rules

### Pre-Sync Checks
1. **Title Length**: Etsy titles must be ≤ 140 chars
2. **Required Fields**: title, description, price, quantity, images
3. **Price Sanity**: Base price between $5-$100
4. **Inventory**: Quantity > 0
5. **Image Count**: Minimum 1 image, recommended 5

### Post-Sync Checks
1. **API Response**: Status code 200 or 201
2. **Listing URL**: Valid URL returned
3. **Inventory Match**: Synced quantity matches input
4. **Duplicate Check**: No duplicate SKUs on platform

### Error Handling
- **API Failure**: Retry with exponential backoff (max 3 attempts)
- **Invalid Data**: Log error to `/outputs/analytics/errors_YYYY-MM-DD.json`
- **Rate Limit Hit**: Wait and retry after cooldown
- **Missing Images**: Use placeholder image, flag for manual review

---

## Special Modes

### 1. Bulk Mode (De-Aggregate Listings)
**Use Case**: Split "World Bracelet Collection" into 40 individual country listings

**Process**:
1. Read `/data/product-specs/bracelets_bulk.json`
2. For each country in `countries` array:
   - Generate individual listing
   - Assign unique SKU: `[COUNTRY_CODE]-BRC-001`
   - Create country-specific title/description/tags
   - Set inventory: `total_inventory / num_countries`
3. Output 40 separate JSON files
4. Optionally sync all at once (respect rate limits)

### 2. Reactivation Mode (Optimize Existing)
**Use Case**: Reactivate necklaces on Etsy with improved SEO

**Process**:
1. Fetch existing listings via Etsy API
2. Analyze current title, tags, description
3. Generate improved versions using `/templates/product_listing.md`
4. Show diff (old vs new)
5. Update listings via API (PATCH request)

### 3. White Label Mode (Influencer Stores)
**Use Case**: Generate product catalog for influencer's custom Shopify store

**Process**:
1. Read `/data/influencers/[influencer_id].json` (brand customizations)
2. Apply influencer's branding (colors, logo, discount code)
3. Generate Shopify products with influencer attribution
4. Output to `/outputs/white-label-stores/[influencer_id]/`
5. Optionally deploy to influencer's Shopify store via API

---

## Success Metrics

Track in `/outputs/analytics/`:

1. **Listings Created**: Count of new products synced
2. **SEO Score**: Average keyword density, title quality
3. **API Success Rate**: Successful syncs / total attempts
4. **Inventory Coverage**: Products listed / total inventory SKUs
5. **Sync Time**: Average time per listing (target: < 5 seconds)

---

## Related Directives

- **`inventory_manager.md`** - Tracks stock levels, triggers this directive when inventory changes
- **`etsy_optimizer.md`** - A/B tests titles/tags, feeds improvements back to this directive
- **`digital_addon_generator.md`** - Creates Journey Maps and Heritage Crests referenced in listings
- **`white_label_setup.md`** - Uses this directive to generate influencer store catalogs

---

## Example Usage

### Command (Human):
```bash
# Generate all bracelet listings
claude-code "Execute product_controller directive for bracelets in bulk mode"
```

### Command (Claude Code):
1. Read `/data/product-specs/bracelets_bulk.json`
2. Generate 40 country-specific listings
3. Create AI images for each
4. Output to `/outputs/etsy-listings/` and `/outputs/shopify-products/`
5. Sync to platforms (if API credentials present)
6. Update `/context/progress.md` with results

---

## Version History

- **v1.0** (2025-12-22): Initial directive created
- **Status**: Ready for implementation
- **Next Steps**: Create execution scripts (`etsy_api_sync.py`, `shopify_sync.py`)

---

**Related Documentation**:
- Embrace Flag Vision: `/Plan/Embrace Flag Vision.txt`
- Todo Item #1: `/Plan/Todo_embrace`
- Template: `/templates/product_listing.md` (to be created)
- Brand Guidelines: `/templates/brand.json` (to be created)
