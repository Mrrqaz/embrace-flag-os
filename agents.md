# Embrace Flag Brain - Project Context

This file acts as the single source of truth for Project Context, Session State, Architecture, and Codebase Inventory.
**ALWAYS** read this file at the start of a session.

**Framework:** Digital Organizational Employee (DOE)
**Model:** Directives (SOPs) → Orchestration (Claude) → Execution (Scripts)

---

## 1. Session State & Progress (Dynamic)

**Current Phase:** Task 1 of 20 - Initialize "Embrace Flag Brain" (DOE Framework)
**Status:** 🟢 COMPLETED (Framework Initialized)

### Active Task
- **Task 1:** Initialize "Embrace Flag Brain" (DOE Framework) - **DONE**

### Project History Summary
- **Dec 22, 2025:** Framework Initialization. Created folder structure, core directives (`product_controller.md`), context files, and output directories. Defined security rules (.gitignore).

### Immediate Next Steps (Priority Order)
1.  **Task 2:** Build "Product Controller" Sub-Agent (`etsy_api_sync.py`, `shopify_sync.py`).
2.  **Task 3:** Reactivate & Optimize Necklaces on Etsy.
3.  **Task 4:** De-Aggregate Bracelet Listings (40x single country).
4.  **Task 5:** Implement "Velvet Tax" & Bundles.
5.  **Supporting Files:** Create `/templates/brand.json` and `/executions/requirements.txt`.

---

## 2. Project Rules & Core Principles

**Name:** Embrace Flag | **Mission:** Evaluate cultural identity through products.
**Business Model:** Direct Sales (Etsy/Shopify), White Label (Store-in-a-Box), Affiliate Upsells.

### Core Principles
1.  **Representation Over Exploitation:** Celebrate cultures, don't commodify. Avoid stereotypes.
2.  **Speed to Market:** Use AI to 5x catalog generation. Deploy stores in < 1 hour.
3.  **Modular Scalability:** Products as modules (Bracelet + Country Variant).
4.  **Data-Driven Iteration:** Track sales, A/B test, kill losers fast.

### Brand & ICP
-   **Audience:** Diaspora Millennials/Gen Z (22-35). Value authenticity, representation.
-   **Tone:** Empowering, inclusive, celebratory. "Celebrate your roots", NOT "Exotic artifacts".
-   **Visuals:** Heritage-specific colors + Gold accents. Montserrat Bold / Open Sans Regular.

### Service Offerings
1.  **Direct Sales:** Etsy/Shopify (40-60% margin).
2.  **White Label:** Influencer stores (20% commission).
3.  **Affiliate Upsells:** NordVPN, Wise, iTalki (Post-purchase).

### Anti-Goals
-   No Cultural Appropriation.
-   No Political Statements.
-   No Religious Imagery.
-   No Fast Fashion Waste.
-   No Dashboard Complexity (Zero-dashboard model for influencers).

---

## 3. Architecture & Decisions Log

### Tech Stack
-   **E-Commerce:** Etsy (Marketplace), Shopify (Headless/White Label).
-   **Automation:** Claude Code (DOE Framework), GitHub + n8n (Repo Bot).
-   **AI Creative:** Flux.1/Ideogram (Images).
-   **APIs:** Mapbox (Maps), NamSor (Heraldry), Etsy v3, Shopify Storefront.

### Active Decisions Log

**DEC-001: Adopt DOE Framework from Autoage Brain (2025-12-22)**
- **Decision:** Use Directives/Orchestration/Execution framework.
- **Rationale:** Proven pattern, consistent methodology, easier for Claude.
- **Impact:** Folder structure mirrors autoage-brain.

**DEC-002: Product Controller as First Directive (2025-12-22)**
- **Decision:** Prioritize `product_controller.md`.
- **Rationale:** Foundation for Tasks 2-5 (reactivation, bundles).
- **Impact:** Enables rapid SKU generation.

**DEC-003: Security-First .gitignore (2025-12-22)**
- **Decision:** Exclude `/executions/`, `/outputs/`, and sensitive `/data/`.
- **Rationale:** Prevent leaking API keys and client data.
- **Impact:** API keys must go in `.env`.

**DEC-004: Output Folder Structure by Platform (2025-12-22)**
- **Decision:** Organize `/outputs/` by type (etsy-listings, images) not date.
- **Rationale:** Easier to navigate 200+ SKUs.
- **Impact:** Product Controller sorts outputs automatically.

**DEC-005: Data Folder Structure by Entity Type (2025-12-22)**
- **Decision:** Organize `/data/` by entity (inventory, suppliers, influencers).
- **Rationale:** Matches business logic.
- **Impact:** Clear input paths for directives.

### Pending Decisions
-   **PD-001:** Image Gen Strategy (Flux vs Ideogram vs Midjourney).
-   **PD-002:** Etsy API vs Manual CSV Upload.
-   **PD-003:** White Label Deployment (Shopify API vs GitHub Repo).

---

## 4. Codebase Inventory

### Directory Structure
```
embraceflag-brain/
├── directives/             # SOPs (Markdown) - Manager Instructions
├── executions/             # Python Scripts (Git Ignored)
├── context/                # Project Memory (This file)
├── templates/              # Reusable assets (Brand, Listings)
├── outputs/                # Generated files (Git Ignored)
│   ├── etsy-listings/
│   ├── shopify-products/
│   ├── images/
│   ├── white-label-stores/
│   └── social-content/
└── data/                   # Input Data (Sensitive/Ignored)
    ├── inventory/
    ├── suppliers/
    ├── product-specs/
    └── influencers/
```

### Key Files
-   **Directives (Priority Order):**
    1.  `product_controller.md` (Active) - Generate Listings
    2.  `inventory_manager.md` (Planned) - Track Stock
    3.  `etsy_optimizer.md` (Planned) - SEO Optimization
    4.  `white_label_setup.md` (Planned) - Influencer Stores
    5.  `digital_addon_generator.md` (Planned) - Maps/Crests
    6.  `supply_chain_orchestrator.md` (Planned) - Order Routing
    7.  `content_generator.md` (Planned) - Social Media
    8.  `affiliate_integration.md` (Planned) - Upsells
-   **Context:** `claude.md` (Master Record).
    -   `embrace_flag_vision.md` (Embrace Flag Vision + Expanded Architecture - Full Verbatim).
-   **Data:** `/data/product-specs/` (JSON definitions for SKUs).

---

## 5. Protocols

### Session Management

**Ending a Session:**
1.  **Summarize:** Move completed "Active Work" items into specific bullet points in "Project History Summary" (Section 1).
2.  **Update State:** Update "Current Phase", "Active Status", and "Immediate Next Steps".
3.  **Document:** Add any new major decisions to "Decisions Log".

### Context Overflow & Baton Pass Protocol

When context reaches 85%+ usage, generate a **Handoff Prompt**:
1.  Current State (Active files, last completed task).
2.  Next Steps.
3.  Instruction to read this file (`claude.md`).
