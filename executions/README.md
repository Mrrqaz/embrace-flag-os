# Executions - Python/Bash Scripts

This folder contains **Execution Scripts**: Python and Bash scripts that implement the directives in `/directives/`.

**SECURITY WARNING**: This folder is **excluded from git** (see `.gitignore`) because scripts may contain API keys during development. Always use `.env` files for credentials in production.

---

## What is an Execution Script?

An execution script is the **"hands"** of the Digital Employee:
- **Directives** (in `/directives/`) describe *what* to do in plain English
- **Execution Scripts** (here) are the code that *does* it

Every script should:
1. Reference its related directive in the docstring
2. Read inputs from `/data/` or `/templates/`
3. Write outputs to `/outputs/`
4. Log errors to `/outputs/analytics/errors_YYYY-MM-DD.json`

---

## Planned Scripts

| Script | Related Directive | Purpose | APIs Used | Status |
|--------|-------------------|---------|-----------|--------|
| `etsy_api_sync.py` | `product_controller.md` | Create/update/delete Etsy listings | Etsy API v3 | 📝 Todo |
| `shopify_sync.py` | `product_controller.md`, `white_label_setup.md` | Create Shopify products/stores | Shopify Storefront API | 📝 Todo |
| `flux_image_generator.py` | `product_controller.md`, `digital_addon_generator.md` | Generate AI product images | Flux.1 or Ideogram API | 📝 Todo |
| `mapbox_diaspora_map.py` | `digital_addon_generator.md` | Create Diaspora Journey Maps | Mapbox API | 📝 Todo |
| `namstor_heraldry.py` | `digital_addon_generator.md` | Generate Heritage Heraldry crests | NamSor API | 📝 Todo |
| `white_label_generator.py` | `white_label_setup.md` | Repo-Manipulator Bot (GitHub + Shopify) | GitHub API, Shopify API | 📝 Todo |
| `social_uploader.py` | `content_generator.md` | Post to TikTok/Instagram/YouTube | Platform APIs | 📝 Todo |
| `inventory_tracker.py` | `inventory_manager.md` | Track stock levels, trigger reorders | Internal | 📝 Todo |
| `seo_analyzer.py` | `etsy_optimizer.md` | Analyze Etsy listings for SEO quality | Etsy API v3 | 📝 Todo |

---

## Script Template (Python)

Every script should follow this structure:

```python
#!/usr/bin/env python3
"""
[Script Name] - [One-line description]

Related Directive: /embraceflag-brain/directives/[directive_name].md

Purpose:
    [What this script does]

Usage:
    python [script_name].py [arguments]

Environment Variables (required):
    - API_KEY_NAME: [Description]
    - ANOTHER_KEY: [Description]

Example:
    python etsy_api_sync.py --create --file /outputs/etsy-listings/BR-BRC-001_etsy_2025-12-22.json
"""

import os
import sys
import json
import logging
from datetime import datetime
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(f'/outputs/analytics/{os.path.basename(__file__)}_log_{datetime.now().strftime("%Y-%m-%d")}.json'),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger(__name__)

# Constants
API_KEY = os.getenv('API_KEY_NAME')
if not API_KEY:
    logger.error("API_KEY_NAME not found in environment variables")
    sys.exit(1)

def main():
    """Main execution function"""
    try:
        # Your code here
        logger.info("Script started")

        # Example: Read input
        with open('/data/product-specs/sample.json', 'r') as f:
            data = json.load(f)

        # Example: Process data
        result = process_data(data)

        # Example: Write output
        output_path = f'/outputs/results_{datetime.now().strftime("%Y-%m-%d")}.json'
        with open(output_path, 'w') as f:
            json.dump(result, f, indent=2)

        logger.info(f"Script completed. Output: {output_path}")

    except Exception as e:
        logger.error(f"Error: {str(e)}", exc_info=True)
        sys.exit(1)

def process_data(data):
    """Process input data"""
    # Your processing logic here
    return data

if __name__ == '__main__':
    main()
```

---

## Security Best Practices

### 1. NEVER Hardcode API Keys
❌ **Bad**:
```python
API_KEY = "sk-1234567890abcdef"
```

✅ **Good**:
```python
from dotenv import load_dotenv
load_dotenv()
API_KEY = os.getenv('ETSY_API_KEY')
```

### 2. Use `.env` Files
Create a `.env` file in the project root (NOT in git):
```bash
# Etsy
ETSY_API_KEY=your_key_here
ETSY_SHOP_ID=12345678

# Shopify
SHOPIFY_ACCESS_TOKEN=your_token_here
SHOPIFY_STORE_URL=https://yourstore.myshopify.com

# AI APIs
FLUX_API_KEY=your_key_here
IDEOGRAM_API_KEY=your_key_here
CLAUDE_API_KEY=your_key_here

# Maps & Genealogy
MAPBOX_API_KEY=your_key_here
NAMSTOR_API_KEY=your_key_here

# Social Media
TIKTOK_ACCESS_TOKEN=your_token_here
INSTAGRAM_ACCESS_TOKEN=your_token_here
YOUTUBE_API_KEY=your_key_here
```

### 3. Validate Inputs
Always check inputs before processing:
```python
def validate_product_data(data):
    required_fields = ['title', 'price', 'sku']
    for field in required_fields:
        if field not in data:
            raise ValueError(f"Missing required field: {field}")

    if data['price'] <= 0:
        raise ValueError("Price must be > 0")

    return True
```

### 4. Handle API Rate Limits
Use exponential backoff for retries:
```python
import time
from requests.exceptions import RequestException

def api_call_with_retry(url, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = requests.get(url)
            response.raise_for_status()
            return response.json()
        except RequestException as e:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # 1s, 2s, 4s
                logger.warning(f"Retry {attempt + 1}/{max_retries} after {wait_time}s")
                time.sleep(wait_time)
            else:
                logger.error(f"API call failed after {max_retries} attempts")
                raise
```

### 5. Log Everything
```python
logger.info(f"Processing SKU: {sku}")
logger.warning(f"Low stock for SKU {sku}: {quantity} units")
logger.error(f"API error: {error_message}")
```

---

## Error Handling Pattern

Every script should handle errors gracefully:

```python
def safe_api_call(func, *args, **kwargs):
    """Wrapper for API calls with error handling"""
    try:
        return func(*args, **kwargs)
    except requests.exceptions.HTTPError as e:
        if e.response.status_code == 429:
            logger.error("Rate limit exceeded. Retry later.")
            raise
        elif e.response.status_code == 401:
            logger.error("Authentication failed. Check API key.")
            raise
        else:
            logger.error(f"HTTP error: {e}")
            raise
    except requests.exceptions.ConnectionError:
        logger.error("Network connection failed")
        raise
    except Exception as e:
        logger.error(f"Unexpected error: {str(e)}")
        raise
```

---

## Testing Guidelines

### 1. Use Sample Data
Create test data in `/data/test/`:
```json
// /data/test/sample_product.json
{
  "title": "Test Brazil Bracelet",
  "price": 12.99,
  "sku": "TEST-BR-001",
  "quantity": 10
}
```

### 2. Dry Run Mode
Add a `--dry-run` flag:
```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('--dry-run', action='store_true', help='Test mode (no API calls)')
args = parser.parse_args()

if args.dry_run:
    logger.info("DRY RUN MODE - No actual API calls will be made")
```

### 3. Unit Tests (Optional)
For complex scripts, add tests:
```python
# test_etsy_api_sync.py
import unittest
from etsy_api_sync import format_listing

class TestEtsySync(unittest.TestCase):
    def test_format_listing(self):
        input_data = {"title": "Test", "price": 12.99}
        result = format_listing(input_data)
        self.assertIn("title", result)
        self.assertEqual(result["price"], 12.99)

if __name__ == '__main__':
    unittest.main()
```

---

## API Documentation Links

### E-Commerce
- **Etsy API v3**: https://developers.etsy.com/documentation
  - Authentication: OAuth 2.0
  - Rate limit: 10 requests/second
  - Endpoints: Listings, Images, Inventory, Shipping

- **Shopify Storefront API**: https://shopify.dev/docs/api/storefront
  - Authentication: Access Token
  - Rate limit: 2 requests/second (burst: 50/10s)
  - GraphQL-based

### AI & Images
- **Flux.1**: https://github.com/black-forest-labs/flux
  - Open-source, self-hosted
  - Requires GPU (or use Replicate API)

- **Ideogram API**: https://ideogram.ai/api
  - REST API
  - Pricing: ~$10/month for 1000 images

### Maps & Genealogy
- **Mapbox API**: https://docs.mapbox.com/api/
  - Endpoints: Geocoding, Directions, Static Maps
  - Free tier: 50,000 requests/month

- **NamSor API**: https://www.namsor.com/api/
  - Surname origin detection
  - Free tier: 500 requests/month

### Social Media
- **TikTok API**: https://developers.tiktok.com/
  - Video upload, account management
  - Requires app approval

- **Instagram Graph API**: https://developers.facebook.com/docs/instagram-api/
  - Photo/video upload, insights
  - Requires Facebook app + approval

- **YouTube Data API v3**: https://developers.google.com/youtube/v3
  - Video upload, playlists, comments
  - Free tier: 10,000 quota units/day

---

## Dependencies (`requirements.txt`)

Create a `requirements.txt` file with all Python dependencies:

```txt
# Core
python-dotenv==1.0.0
requests==2.31.0

# E-Commerce APIs
shopify-python-api==12.3.0
etsy-python==1.0.0  # (unofficial, or use requests directly)

# AI & Images
replicate==0.15.0  # For Flux.1 via Replicate
pillow==10.2.0
openai==1.10.0  # If using Claude/GPT APIs

# Maps & Genealogy
mapbox==0.18.1

# Data Processing
pandas==2.2.0
airtable-python-wrapper==0.15.3  # If using Airtable

# Utilities
tqdm==4.66.1  # Progress bars
click==8.1.7  # CLI arguments
pyyaml==6.0.1

# Testing
pytest==7.4.4
requests-mock==1.11.0
```

Install with:
```bash
pip install -r requirements.txt
```

---

## File Organization

```
executions/
├── README.md                    (this file)
├── requirements.txt             (Python dependencies)
│
├── etsy_api_sync.py             (Etsy CRUD)
├── shopify_sync.py              (Shopify CRUD)
├── flux_image_generator.py      (AI images)
├── mapbox_diaspora_map.py       (Journey Maps)
├── namstor_heraldry.py          (Heritage Crests)
├── white_label_generator.py     (Influencer stores)
├── social_uploader.py           (Social media posting)
├── inventory_tracker.py         (Stock management)
├── seo_analyzer.py              (Etsy SEO quality)
│
├── utils/                       (Shared utilities)
│   ├── __init__.py
│   ├── api_helpers.py           (Retry logic, rate limiting)
│   ├── validators.py            (Input validation)
│   └── formatters.py            (Output formatting)
│
└── tests/                       (Unit tests - optional)
    ├── test_etsy_api_sync.py
    ├── test_shopify_sync.py
    └── ...
```

---

## Execution Workflow

### 1. Manual Execution
```bash
python executions/etsy_api_sync.py --create --file outputs/etsy-listings/BR-BRC-001_etsy_2025-12-22.json
```

### 2. Via Claude Code (Preferred)
```bash
claude-code "Execute product_controller directive for bracelets in bulk mode"
```

Claude will:
1. Read `/directives/product_controller.md`
2. Generate listing JSONs to `/outputs/etsy-listings/`
3. Call `python executions/etsy_api_sync.py --create --file [path]` for each listing
4. Log results to `/outputs/analytics/sync_log_YYYY-MM-DD.json`

### 3. Automated (Future)
- Use cron jobs or GitHub Actions for scheduled runs
- Example: Sync inventory every 6 hours

---

## Self-Annealing Principle

From the Digital Employee framework:

> **Self-Annealing**: AI autonomously fixes broken scripts without user intervention.

If a script fails:
1. Claude reads the error log
2. Claude diagnoses the issue (e.g., API rate limit, missing field)
3. Claude edits the script to fix it
4. Claude retries the execution
5. Claude updates `/context/decisions.md` with the fix

**Example**:
```
Error: KeyError: 'price' in etsy_api_sync.py line 42

Claude's fix:
- Add validation: if 'price' not in data: raise ValueError("Missing price")
- Update script to handle missing fields gracefully
- Log to decisions.md: "DEC-006: Added price validation to prevent KeyError"
```

---

## Version Control Strategy

### What Goes in Git
- ✅ `README.md` (this file)
- ✅ `requirements.txt`
- ✅ `utils/` folder (shared utilities)

### What Does NOT Go in Git
- ❌ All `.py` scripts (may contain API keys during dev)
- ❌ `.env` files (credentials)
- ❌ `__pycache__/` (Python cache)

### Production Workflow
Once scripts are production-ready and use `.env` properly:
1. Remove any hardcoded secrets
2. Add scripts to git
3. Update `.gitignore` to allow specific scripts:
   ```
   # In .gitignore
   executions/**/*.py
   !executions/etsy_api_sync.py  # Allow this one
   ```

---

## Next Steps

1. **Create `requirements.txt`** with dependencies
2. **Write `etsy_api_sync.py`** (highest priority)
3. **Write `shopify_sync.py`**
4. **Test with sample data** from `/data/test/`
5. **Document learnings** in `/context/decisions.md`

---

**Last Updated**: 2025-12-22
**Script Count**: 0 created, 9 planned
**Framework Status**: Task 1/20 completed (Executions folder initialized)
