# MDMagic Claude Skill

A Claude Skill that teaches Claude how to convert markdown into professional documents using **MDMagic** — DOCX, PDF, and HTML output using your own Word templates (your letterhead, your branding, your fonts) or any of 15 designer-built templates.

## What this skill does

Once installed, ask Claude things like:

- "Convert this report into an Executive Platinum PDF"
- "Which template should I use for a wedding invitation?"
- "Render this in landscape with the Legal Burgundy template"
- "How many credits will this 800-word doc cost?"
- "Validate this markdown before I convert it"

Claude picks the right MCP tool, calls it correctly, and surfaces the result with download link, credit cost, and remaining balance.

## Prerequisites

This skill is a **wrapper around the MDMagic MCP server**. You need the MCP server installed first:

1. Get an MDMagic API key at <https://mdmagic.ai/account>
2. Configure the MCP server in your Claude client. For Claude Desktop:

   ```json
   {
     "mcpServers": {
       "mdmagic": {
         "command": "npx",
         "args": ["-y", "@mdmagic/mcp-server@latest"],
         "env": {
           "MDMAGIC_API_KEY": "mdmagic-xxxxxxxxxxxxxxxx"
         }
       }
     }
   }
   ```

   Or use the hosted Streamable HTTP endpoint at `https://api.mdmagic.ai/mcp`.

   Full setup instructions: <https://mdmagic.ai/mcp>

3. Restart your Claude client.

## Installing the skill

### Claude.ai (Pro / Max / Team)

1. Download `mdmagic-skill.zip` from the [latest release](https://github.com/MDMagic-MCP/mdmagic-skill/releases/latest).
2. Open Claude.ai → Settings → Features → Custom skills.
3. Click "Add custom skill" and upload the `.zip`.

### Claude Code

```bash
# Project-level (only this repo)
mkdir -p .claude/skills
cp -r SKILL.md TOOLS.md .claude/skills/mdmagic-documents/

# OR user-level (every project)
mkdir -p ~/.claude/skills/mdmagic-documents
cp -r SKILL.md TOOLS.md ~/.claude/skills/mdmagic-documents/
```

### Claude API

Upload via the Skills API:

```bash
zip -r mdmagic-skill.zip SKILL.md TOOLS.md
curl -X POST https://api.anthropic.com/v1/skills \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -F "file=@mdmagic-skill.zip"
```

## What's in the skill

| File | Purpose |
|---|---|
| `SKILL.md` | The skill definition — frontmatter + workflow Claude follows |
| `TOOLS.md` | Reference for the 10 MDMagic MCP tools — input/output specs |
| `README.md` | This file |

## Tool inventory

The skill uses these MCP tools (all prefixed `mdmagic:` when invoked):

- `convert_document` — markdown → DOCX/PDF/HTML
- `validate_markdown` — pre-flight syntax check
- `estimate_conversion_cost` — credit estimate before converting
- `check_credit_balance` — current balance
- `list_all_templates` — full catalog with category filter
- `list_builtin_templates` — built-in templates only
- `list_custom_templates` — user's custom templates only
- `get_template_details` — variant matrix for a specific template
- `recommend_template` — purpose → template suggestion
- `show_default_settings` — user's saved page/orientation defaults

Full reference in [TOOLS.md](TOOLS.md).

## License

MIT — see [LICENSE](LICENSE).

## Related

- **MDMagic** — <https://mdmagic.ai>
- **MCP server (npm)** — <https://www.npmjs.com/package/@mdmagic/mcp-server>
- **MCP server (GitHub)** — <https://github.com/MDMagic-MCP/mdmagic-mcp-server>
- **Smithery listing** — <https://smithery.ai/server/mdmagic/mdmagic-mcp-server>
