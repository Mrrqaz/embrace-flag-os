# Directives - Plain English SOPs

This folder contains **Directives**: Plain English instructions that Claude Code executes as a "Digital Employee."

---

## What is a Directive?

A directive is a **Standard Operating Procedure (SOP)** written in markdown that tells Claude Code:
- **What** needs to be done (objective)
- **How** to do it (process steps)
- **What inputs** are required (data sources)
- **What outputs** to generate (deliverables)
- **What constraints** to follow (rules, limits)

Think of directives as job descriptions for an AI employee.

---

## Directive Format (Standard Template)

Every directive should follow this structure:

```markdown
# [Directive Name]

## Objective
[One sentence describing the goal]

---

## Inputs Required

### 1. [Input Source Name]
- **Location**: `/path/to/input/`
- **Format**: JSON, CSV, etc.
- **Required Fields**: field1, field2, field3

### 2. [Another Input]
...

---

## Process

### Step 1: [Action]
1. Sub-step 1
2. Sub-step 2
3. Sub-step 3

### Step 2: [Next Action]
...

---

## Output Format

### Primary Outputs
- **[Output Type]**: `/path/to/output/[filename_pattern]`

### File Naming Convention
- Pattern: `[Entity]_[Type]_[DATE].ext`
- Example: `BrazilBracelet_Etsy_2025-12-22.json`

---

## Constraints

### [Category] Limits
- Constraint 1
- Constraint 2

### [Category] Guidelines
- Guideline 1
- Guideline 2

---

## Tools & APIs

### Required
- **[Tool Name]**: Purpose
  - Credentials: Where to find them
  - Rate limit: X requests/second

### Optional
- **[Tool Name]**: Purpose

### Execution Scripts
- `/executions/script_name.py` - Description

---

## Validation Rules

### Pre-Execution Checks
1. Check 1
2. Check 2

### Post-Execution Checks
1. Check 1
2. Check 2

### Error Handling
- Error scenario → How to handle

---

## Special Modes (Optional)

### 1. [Mode Name]
**Use Case**: When to use this mode

**Process**:
1. Step 1
2. Step 2

---

## Success Metrics (Optional)

Track in `/outputs/analytics/`:
1. Metric 1
2. Metric 2

---

## Related Directives (Optional)

- **`other_directive.md`** - How it relates

---

## Example Usage (Optional)

### Command:
\`\`\`bash
claude-code "Execute [directive_name] for [specific task]"
\`\`\`

### Process:
1. Claude does X
2. Claude does Y
3. Claude outputs Z

---

## Version History

- **v1.0** (YYYY-MM-DD): Initial directive created
- **Status**: [Ready for implementation | In progress | Completed]
```

---

## Existing Directives

| Directive | Purpose | Priority | Status |
|-----------|---------|----------|--------|
| `product_controller.md` | Generate Etsy/Shopify listings (3 modes: Bulk, Reactivation, White Label) | 🔥 High | ✅ Created |
| `inventory_manager.md` | Track stock levels, trigger reorders | 🔥 High | 📝 Todo |
| `etsy_optimizer.md` | A/B test titles/tags for SEO | 🟡 Medium | 📝 Todo |
| `white_label_setup.md` | Generate influencer stores (Store-in-a-Box) | 🔥 High | 📝 Todo |
| `digital_addon_generator.md` | Create Diaspora Journey Maps, Heritage Heraldry | 🟡 Medium | 📝 Todo |
| `supply_chain_orchestrator.md` | Coordinate orders across platforms | 🟡 Medium | 📝 Todo |
| `content_generator.md` | Create TikTok/Reels/YouTube content | 🟢 Low | 📝 Todo |
| `affiliate_integration.md` | Set up NordVPN, Wise, iTalki upsells | 🟢 Low | 📝 Todo |

---

## Writing Guidelines

### 1. Use Clear, Actionable Language
- ✅ "Generate Etsy listing with 13 tags"
- ❌ "Create some tags for Etsy"

### 2. Specify Exact Paths
- ✅ `/data/product-specs/bracelets_bulk.json`
- ❌ "the product data file"

### 3. Include Examples
- Show sample inputs, outputs, file formats
- Use code blocks for JSON/CSV structures

### 4. Define Success Criteria
- How does Claude know the task is done?
- What validation checks should run?

### 5. Link to Execution Scripts
- Every directive should reference its Python/Bash scripts
- Example: `/executions/etsy_api_sync.py`

### 6. Plan for Error Handling
- What happens if API fails?
- What if input data is missing?

### 7. Keep It Modular
- Each directive should be self-contained
- Reference other directives when needed (e.g., "after running `inventory_manager.md`...")

---

## Directive Lifecycle

### 1. Creation
- Copy template above
- Fill in all sections
- Commit to git

### 2. Implementation
- Create execution scripts in `/executions/`
- Test with sample data
- Update status to "Ready"

### 3. Execution
- Claude reads directive
- Runs process steps
- Generates outputs

### 4. Iteration
- Update directive based on learnings
- Add special modes if needed
- Document version history

---

## Key Principles

### 1. Plain English, Not Code
Directives are instructions for Claude, not Python scripts. Use natural language.

### 2. Self-Documenting
Anyone (human or AI) should understand the directive without external context.

### 3. Version Controlled
Directives live in git. Execution scripts (with API keys) do not.

### 4. Testable
Every directive should be testable with sample data before production use.

---

## Example: Minimal Directive

```markdown
# Email Drafter

## Objective
Generate personalized cold email sequences for B2B prospects.

---

## Inputs Required

### 1. Lead List
- **Location**: `/data/leads/prospects.csv`
- **Format**: CSV with columns: company, contact_name, email, industry
- **Required Fields**: company, contact_name, email

### 2. Email Template
- **Location**: `/templates/email_sequence.json`
- **Contains**: Subject line patterns, body templates

---

## Process

### Step 1: Load Lead Data
1. Read `/data/leads/prospects.csv`
2. Validate required fields are present
3. Filter out invalid emails

### Step 2: Generate Email Sequence
For each lead:
1. Personalize subject line with company name
2. Generate 3-email sequence (intro, follow-up, breakup)
3. Include value proposition from `/templates/brand.json`

### Step 3: Output to File
1. Save to `/outputs/email-sequences/[COMPANY]_sequence_YYYY-MM-DD.json`
2. Log generation to `/outputs/analytics/email_log_YYYY-MM-DD.json`

---

## Output Format

**Primary Outputs**: `/outputs/email-sequences/[COMPANY]_sequence_YYYY-MM-DD.json`

**File Structure**:
```json
{
  "lead": {"company": "...", "contact_name": "...", "email": "..."},
  "emails": [
    {"subject": "...", "body": "...", "send_day": 0},
    {"subject": "...", "body": "...", "send_day": 3},
    {"subject": "...", "body": "...", "send_day": 7}
  ]
}
```

---

## Constraints

- **Email Length**: Max 150 words per email
- **Tone**: Professional but conversational
- **Personalization**: Include company name at least once

---

## Tools & APIs

### Execution Scripts
- `/executions/email_generator.py` - Generates sequences using Claude API

---

## Validation Rules

### Pre-Generation
1. CSV has required columns
2. Email addresses are valid format

### Post-Generation
1. All 3 emails generated per lead
2. No placeholders left unfilled (e.g., `[COMPANY]`)

---

## Version History

- **v1.0** (2025-12-22): Initial directive created
```

---

## Reference Materials

- **Autoage Brain Directives**: `/autoage-brain/directives/` (examples)
- **Digital Employee Framework**: `/Plan/Digital Employee.txt`
- **Todo List**: `/Plan/Todo_embrace` (directive priorities)

---

**Last Updated**: 2025-12-22
**Directive Count**: 1 created, 7 planned
