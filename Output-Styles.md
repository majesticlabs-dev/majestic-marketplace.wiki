# Output Styles

Configure how Claude Code formats its responses using pre-built styling guides.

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

## Installation

Output styles are installed via the installer (option 2):

```bash
curl -fsSL https://raw.githubusercontent.com/majesticlabs-dev/majestic-marketplace/master/install.sh | bash
```

This downloads styles to `~/.claude/output-styles/`.

## How to Use

### Option 1: Add to CLAUDE.md (Persistent)

Append your preferred style to your global or project CLAUDE.md:

```bash
# Global (applies to all projects)
cat ~/.claude/output-styles/ultra-concise.md >> ~/.claude/CLAUDE.md

# Project-specific
cat ~/.claude/output-styles/bullet-points.md >> ./CLAUDE.md
```

### Option 2: Reference in Prompts (Per-Session)

Tell Claude to use a specific style at the start of your session:

```
Use the formatting guidelines from ~/.claude/output-styles/bullet-points.md
```

### Option 3: Include in Custom Commands

Reference a style in your custom command files:

```markdown
---
description: My custom command
---

Follow the output format defined in ~/.claude/output-styles/table-based.md.

[rest of command...]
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
- Currently active in this wiki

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
- Short sentences
- No special characters
- Clear pronunciation

### genui
- Generated UI component descriptions
- Useful for design discussions
- Includes styling and layout details

### html-structured
- HTML-formatted output
- Good for web content or email templates
- Semantic structure

## Switching Styles

To switch from one style to another:

1. Edit your CLAUDE.md file
2. Remove the old style section
3. Add the new style content
4. Restart Claude Code session

Or simply tell Claude:
```
Switch to ultra-concise output style
```

[[Home]] | [[Getting-Started]] | [[Global-CLAUDE-MD]]
