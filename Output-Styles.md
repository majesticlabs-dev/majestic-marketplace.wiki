# Output Styles

Configure how Claude Code formats its responses using the built-in output style system.

## Quick Start

```bash
# View available styles and select one
/output-style

# Switch directly to a specific style
/output-style ultra-concise
```

## How It Works

Claude Code has a built-in `/output-style` command that swaps the active formatting guide. Output styles are Markdown files that get appended to the system prompt, controlling response format, tone, and structure.

**Locations:**
- User-level: `~/.claude/output-styles/` (applies to all projects)
- Project-level: `.claude/output-styles/` (overrides user-level)

## Installing Majestic Styles

The Majestic Marketplace provides additional output styles:

```bash
# Option 2 in the installer
curl -fsSL https://raw.githubusercontent.com/majesticlabs-dev/majestic-marketplace/master/install.sh | bash
```

This downloads styles to `~/.claude/output-styles/`.

## Available Styles

| Style | Best For |
|-------|----------|
| `ultra-concise` | Speed. Minimal words, code first, brief status. |
| `bullet-points` | Scanning. Hierarchical structure for complex info. |
| `table-based` | Comparing. Options, features, structured data. |
| `markdown-focused` | Documentation. Rich formatting with headers and code blocks. |
| `yaml-structured` | Machine-readable. Config-style answers. |
| `tts-summary` | Audio. Short sentences, clear pronunciation. |
| `genui` | UI/UX. Generated component descriptions. |
| `html-structured` | Web content. HTML-formatted output. |

## Creating Custom Styles

### Using the Command

```bash
/output-style:new my-style "Description of my custom style"
```

This creates a new style file you can edit.

### Manual Creation

Create a Markdown file in `~/.claude/output-styles/my-style.md`:

```markdown
---
name: my-style
description: My custom formatting guide
keep-coding-instructions: true
---

# Output Style: My Style

[Your formatting instructions here...]

## Response Format
- Use bullet points for lists
- Keep explanations brief
- Show code before explaining
```

**Frontmatter fields:**
- `name`: Style identifier (used with `/output-style <name>`)
- `description`: Shown in the style picker menu
- `keep-coding-instructions`: If true, preserves Claude Code's default coding instructions

## Settings-Based Configuration

You can also set the default style in settings:

**User settings** (`~/.claude/settings.json`):
```json
{
  "outputStyle": "ultra-concise"
}
```

**Project settings** (`.claude/settings.local.json`):
```json
{
  "outputStyle": "bullet-points"
}
```

## Style Details

### ultra-concise
- Absolute minimum words
- No explanations unless critical
- Code first, brief status after
- Best for experienced developers who want speed

### bullet-points
- Hierarchical bullet structure
- Clear visual hierarchy with indentation
- Good for technical documentation and analysis

### table-based
- Tabular format for comparisons
- Great for listing features or options
- Easy scanning of structured data

### markdown-focused
- Rich markdown with headers, code blocks
- Full formatting capabilities
- Best for documentation and detailed explanations

### yaml-structured
- YAML-formatted responses
- Machine-readable output
- Good for configuration-style answers

### tts-summary
- Optimized for text-to-speech
- Short sentences, no special characters
- Clear pronunciation

### genui
- Generated UI component descriptions
- Useful for design discussions
- Includes styling and layout details

### html-structured
- HTML-formatted output
- Good for web content or email templates
- Semantic structure

## Output Styles vs CLAUDE.md

| Aspect | Output Styles | CLAUDE.md |
|--------|---------------|-----------|
| Purpose | Formatting & response structure | Project context & instructions |
| Switched via | `/output-style` command | File editing |
| Scope | Can be toggled per-session | Always active |
| Location | `output-styles/` directory | Project root or `~/.claude/` |

Use output styles for formatting preferences. Use CLAUDE.md for project-specific context, coding guidelines, and persistent instructions.

[[Home]] | [[Getting-Started]] | [[Global-CLAUDE-MD]]
