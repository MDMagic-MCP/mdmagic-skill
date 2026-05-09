# MDMagic MCP Tools — Reference

Full reference for every tool exposed by `@mdmagic/mcp-server`. Tool names are prefixed `mdmagic:` when invoked through Claude.

---

## `convert_document`

The main event. Convert markdown → DOCX / PDF / HTML / all three.

**Inputs:**

| Field | Type | Notes |
|---|---|---|
| `content` | string | Raw markdown. Use this 99% of the time. |
| `filePath` | string | Absolute path to a `.md` file (alternative to `content`). |
| `fileContent` | string | Base64-encoded markdown (binary-safe transports). |
| `fileName` | string | Optional. Output filename without extension. If omitted, derived from first H1. |
| `templateName` | string | **Required.** Template ID e.g. `Executive_Platinum`. UUID for custom templates. |
| `outputFormat` | string | **Required.** `docx`, `pdf`, `html`, or `all`. |
| `pageSize` | string | `A3`, `A4`, `Executive`, `US_Legal`, `US_Letter`. Default A4. |
| `orientation` | string | `Portrait` or `Landscape`. Default Portrait. |

Provide exactly one of `content`, `filePath`, `fileContent`.

**Output:**

```json
{
  "success": true,
  "downloadUrl": "https://api.mdmagic.ai/downloads/secure/abc?key=...&token=...",
  "fileName": "q4-board-pack.pdf",
  "creditsUsed": 14,
  "balanceAfter": 86,
  "expiresAt": "2026-05-09T13:24:15.000Z",
  "message": "Conversion completed successfully"
}
```

The `downloadUrl` is a one-time secure link valid for 60 minutes.

---

## `validate_markdown`

Pre-flight syntax check. Returns green / amber / red.

**Inputs:**

| Field | Type | Notes |
|---|---|---|
| `content` | string | **Required.** Markdown to validate. |
| `filename` | string | Optional label for the response. |

**Output:**

```json
{
  "filename": "report.md",
  "status": "green",
  "message": "Markdown is valid GFM with tables and code blocks.",
  "inputFormat": "gfm",
  "additionalPandocFlags": ["--from=gfm"],
  "detectedFeatures": {
    "tables": true,
    "codeBlocks": true,
    "taskLists": false,
    "math": false
  }
}
```

Status meanings:
- `green` — safe to convert
- `amber` — will convert but with minor caveats
- `red` — fix before converting

---

## `estimate_conversion_cost`

Pre-flight credit estimate. Same input shape as `convert_document` minus the file/path inputs.

**Output:**

```json
{
  "wordCount": 4200,
  "pageCount": 14,
  "totalCredits": 14,
  "breakdown": "14 pages × 1 credit (DOCX base) = 14 credits"
}
```

Cost rules (per page):
- DOCX → 1 credit (base)
- PDF → +1 credit
- HTML → +1 credit
- Custom template → +1 credit

Example: 5-page report as DOCX+PDF+HTML with custom template = 5 × 4 = 20 credits.

---

## `check_credit_balance`

User's current balance.

**Inputs:** none.

**Output:**

```json
{
  "total_credits": 100,
  "subscription_credits": 50,
  "purchased_credits": 50
}
```

Subscription credits renew monthly; purchased credits are permanent. Deduction priority: subscription first, then purchased.

---

## `list_all_templates`

Built-in templates + user's custom uploads.

**Inputs:**

| Field | Type | Notes |
|---|---|---|
| `includeDetails` | boolean | Include variant matrix (page sizes, orientations). Default false. |
| `category` | string | Filter built-in templates. `Business`, `Creative`, `Professional`, or `Technical`. |

**Output:**

```json
{
  "builtinCount": 15,
  "customCount": 2,
  "templates": [
    { "id": "Executive_Platinum", "name": "Executive Platinum", "type": "built-in", "category": "Business", "description": "Boardroom-grade executive template..." },
    ...
  ]
}
```

---

## `list_builtin_templates`

Built-in templates only. Same shape as above, no custom uploads.

**Categories** (with counts):
- Business: 5 (`Business_Purple`, `Executive_Platinum`, `Financial_Blue`, `Premium_Bronze`, `Professional_Azure`)
- Creative: 6 (`Artistic_Aqua`, `Cheese_Burger`, `Designer_Indigo`, `Minimalist_Pro`, `Sage_Serenity`, `Sunset_Vibes`)
- Professional: 2 (`Legal_Burgundy`, `Modern_Legal`)
- Technical: 2 (`Code_Documentation`, `Deep_Data_Blue`)

---

## `list_custom_templates`

User's custom Word templates only. Custom templates are referenced by UUID, not name.

---

## `get_template_details`

Page-size × orientation matrix for a specific template.

**Inputs:**

| Field | Type | Notes |
|---|---|---|
| `templateName` | string | **Required.** Template ID. |

**Output:** all 15 built-in templates support the full 5×2 matrix:
- Page sizes: A3, A4, Executive, US_Legal, US_Letter
- Orientations: Portrait, Landscape

---

## `recommend_template`

Map purpose → real template names. Use this instead of guessing.

**Inputs:**

| Field | Type | Notes |
|---|---|---|
| `purpose` | string | **Required.** Free-text description e.g. "Q4 board pack for investors". |
| `topN` | integer | 1-5, default 3. |

**Output:**

```json
{
  "purpose": "Q4 board pack for investors",
  "rationale": "Executive-grade typography and conservative styling suited to leadership audiences.",
  "recommendations": ["Executive_Platinum", "Premium_Bronze", "Professional_Azure"]
}
```

---

## `show_default_settings`

User's saved page-size and orientation preferences.

**Inputs:** none.

**Output:**

```json
{
  "default_page_size": "A4",
  "default_orientation": "Portrait"
}
```

Use this when the user hasn't specified pageSize/orientation and you want to honor their account defaults instead of using A4/Portrait blindly.
