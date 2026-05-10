---
name: mdmagic-documents
description: Convert markdown into professional DOCX, PDF, and HTML using the user's own Word templates (their letterhead, branding, fonts) or one of MDMagic's 15 designer-built templates. Use when the user wants a polished document — board pack, legal contract, API reference, wedding invitation, code documentation, branded report — anything that needs more than a plain markdown export. Requires the MDMagic MCP server (@mdmagic/mcp-server) to be configured.
---

# MDMagic — Markdown to professional documents

This skill lets you turn markdown into boardroom-grade DOCX, PDF, and HTML using MDMagic's professional templates. The actual conversion happens through the MDMagic MCP server's tools — this skill teaches you when and how to invoke them.

## Before you start

**The MDMagic MCP server must already be installed.** If the user's environment doesn't have `mdmagic:*` tools available, tell them to set it up first:

> The MDMagic MCP server isn't installed yet. To use this skill, add `@mdmagic/mcp-server` to your MCP client config — instructions at https://mdmagic.ai/mcp.

If the tools are available, you'll see them as `mdmagic:convert_document`, `mdmagic:list_all_templates`, etc.

## When to use this skill

Trigger this skill when the user asks for:

- **A formatted document** from markdown — "turn this into a Word doc", "give me a PDF", "render this report"
- **Template selection** — "which template should I use for X?", "show me the templates"
- **Cost or balance questions** — "how many credits will this cost?", "what's my balance?"
- **Markdown sanity checking** — "is this markdown clean?", "will this convert OK?"

If the user just wants Claude to *write* markdown without converting it to a styled file, you don't need this skill.

## Core workflow

### 1. Understand what they want

Ask if it's not clear:
- **Format**: DOCX, PDF, HTML, or all three? `docx` returns a single Word file, `pdf` a single PDF, `html` a single HTML file, `all` a ZIP with all three.
- **Template**: do they have one in mind? If not, infer from the document's purpose and call `mdmagic:recommend_template`.
- **Page size and orientation**: default A4 portrait, but ask if it's a US client (`US_Letter`) or visual-heavy (`Landscape`).

### 2. Validate first for long documents

For any document longer than a few paragraphs, run `mdmagic:validate_markdown` before converting. It catches malformed tables, unclosed code fences, and broken task lists — issues that produce broken output and still cost credits. The tool returns:

- `green` → safe to convert
- `amber` → minor issues, will work with caveats
- `red` → fix before converting

### 3. Estimate cost (optional but friendly)

If the document is large or the user is on the free tier, call `mdmagic:estimate_conversion_cost` first and surface the credit cost. The MCP refuses conversions when balance is too low, so estimating is friendlier than failing.

### 4. Convert

Call `mdmagic:convert_document` with:
- `content` — the markdown text (most common)
- `templateName` — exact ID like `Executive_Platinum`, `Legal_Burgundy`, `Code_Documentation`. **Never invent template names.** Either ask the user, recommend one, or call `mdmagic:list_all_templates`.
- `outputFormat` — `docx`, `pdf`, `html`, or `all`
- `pageSize` — defaults A4
- `orientation` — defaults Portrait
- `fileName` — pass the user's filename (without extension) if they attached a file. Otherwise the API auto-derives from the first H1.

### 5. Surface the result clearly

The response includes:
- `downloadUrl` — secure expiring link (60 minutes)
- `fileName` — actual filename of the converted document
- `creditsUsed` — what this conversion cost
- `balanceAfter` — what's left in their account
- `expiresAt` — exact expiry timestamp

Don't paraphrase these. Show them all.

## Template recommendations by purpose

If the user describes the purpose without naming a template, prefer `mdmagic:recommend_template` over guessing. As a fallback, this is the cheat sheet:

| Purpose | First-choice template | Category |
|---|---|---|
| Board / executive / strategy | `Executive_Platinum` | Business |
| Financial report | `Financial_Blue` | Business |
| General business / proposal | `Professional_Azure` | Business |
| Legal / contract / NDA | `Legal_Burgundy` | Professional |
| API / dev docs / code reference | `Code_Documentation` | Technical |
| Data / analytics / research | `Deep_Data_Blue` | Technical |
| Wedding invitation / creative | `Designer_Indigo` | Creative |
| Restaurant menu / food | `Cheese_Burger` | Creative |
| Wellness / lifestyle | `Sage_Serenity` | Creative |
| Minimalist / clean | `Minimalist_Pro` | Creative |

**Categories** (from `list_builtin_templates`): Business (5), Creative (6), Professional (2), Technical (2). Total 15 built-in templates plus any custom Word templates the user has uploaded.

## Common patterns

### "Convert my markdown" — minimum viable conversion

```
1. Ask: which format (DOCX/PDF/HTML/all)?
2. Ask or recommend template
3. Call convert_document
4. Surface downloadUrl + cost + balance
```

### "I want a PDF of this report"

The user implied PDF format. Still ask about template if you have no info.

```
1. Pick template (recommend_template based on the report content)
2. validate_markdown if document is long
3. convert_document with outputFormat='pdf'
```

### "Which template for a Q4 board pack?"

Pure recommendation flow. Don't convert yet.

```
1. Call recommend_template with purpose
2. Present 2-3 options with rationale
3. Wait for user to pick before converting
```

### "How much will this cost?" / "Check my balance"

```
- Cost: estimate_conversion_cost
- Balance: check_credit_balance
```

## Things to avoid

- **Don't invent template names.** "Modern_Business" or "Standard" don't exist. Always use real IDs from `list_all_templates`.
- **Don't fall back to code execution** to render documents (e.g. via reportlab, python-docx, weasyprint). The user wants MDMagic's templates, not generic Python output. If the MCP isn't available, say so and stop.
- **Don't assume `all` when they only asked for one format.** `outputFormat='all'` returns a ZIP with three files and costs roughly 3× as much. Only use it when they explicitly want everything.
- **Don't paste the whole template list.** It's noise. If you need to show options, group by category and pick the most relevant 3-5.
- **Don't paraphrase the conversion response.** Surface `downloadUrl`, `creditsUsed`, `balanceAfter`, `expiresAt`, `fileName` verbatim — users want exact numbers.

## Reference

- See [TOOLS.md](TOOLS.md) for the full input/output spec of each MCP tool.
- API key setup: https://mdmagic.ai/account
- Marketing / install instructions: https://mdmagic.ai/mcp
- npm: https://www.npmjs.com/package/@mdmagic/mcp-server
- GitHub: https://github.com/MDMagic-MCP/mdmagic-mcp-server
