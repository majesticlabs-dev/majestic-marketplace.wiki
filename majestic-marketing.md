# majestic-marketing

Marketing and SEO tools for Claude Code. Includes 14 specialized agents, 2 commands, and 25 skills.

## Installation

```bash
claude /plugin install majestic-marketing
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Quick SEO audit | `/majestic-marketing:workflows:seo-audit` |
| Comprehensive content check | `/majestic-marketing:workflows:content-check` |
| Optimize for AI citation | `agent llm-optimizer` |
| Build brand authority | `agent authority-builder` |
| Generate brand names | `agent namer` |
| Create sales page | `skill sales-page` |
| Design email nurture | `skill email-nurture` |
| Build content calendar | `skill content-calendar` |

## Agents

### branding
| Agent | Description |
|-------|-------------|
| `namer` | Generate category-defining brand names |

### Traditional SEO
| Agent | Description |
|-------|-------------|
| `authority-builder` | E-E-A-T analysis and optimization |
| `cannibalization-detector` | Keyword overlap detection |
| `content-auditor` | Content quality audit |
| `content-planner` | Topic clusters and content calendar |
| `content-refresher` | Identify outdated content |
| `content-writer` | SEO-optimized content creation |
| `keyword-strategist` | Keyword density, LSI, semantic optimization |
| `meta-optimizer` | Meta titles, descriptions, URLs |
| `snippet-hunter` | Featured snippet optimization |
| `structure-architect` | Header hierarchy, schema, internal linking |

### GEO (AI Visibility)
| Agent | Description |
|-------|-------------|
| `entity-builder` | Brand entity optimization for LLM presence |
| `llm-optimizer` | Optimize for AI citation (ChatGPT, Perplexity, Gemini) |
| `schema-architect` | Schema.org and llms.txt implementation |

## Commands

| Command | Description |
|---------|-------------|
| `workflows:content-check` | Comprehensive content check for SEO and AI |
| `workflows:seo-audit` | Quick SEO audit with recommendations |

## Skills

### Content & Copy
| Skill | Description |
|-------|-------------|
| `content-calendar` | 30-day content calendar with viral ideas |
| `content-optimizer` | Content optimization workflow |
| `content-writer` | Articles with outline-first workflow |
| `copy-editor` | Review and edit for grammar and style |
| `hook-writer` | Attention-grabbing hooks |
| `linkedin-content` | LinkedIn content with algorithm optimization |
| `power-words` | Emotional trigger words from 18 categories |
| `seo-audit` | Comprehensive SEO and GEO audit |
| `slogan-generator` | Marketing slogans with scoring |
| `viral-content` | Viral content frameworks |

### Marketing & Strategy
| Skill | Description |
|-------|-------------|
| `bofu-keywords` | Bottom-of-funnel keywords |
| `competitive-positioning` | Analyze competitors, craft differentiators |
| `customer-discovery` | Find where customers discuss problems |
| `free-tool-arsenal` | Business tech stack with free tools |
| `irresistible-offer` | Direct response marketing offers |
| `landing-page-builder` | Structured landing page copy |
| `market-research` | Comprehensive research with web data |
| `marketing-strategy` | Interactive strategy builder |
| `sales-page` | High-converting sales page templates |
| `traffic-magnet` | Organic traffic acquisition |
| `value-prop-sharpener` | Refine value propositions |

### Acquisition & Retention
| Skill | Description |
|-------|-------------|
| `case-study-writer` | Customer case studies |
| `google-ads-strategy` | Google Ads campaigns |
| `email-nurture` | Automated email sequences |
| `retention-system` | Customer retention with health scoring |

## SEO vs GEO

| Aspect | Traditional SEO | GEO Focus |
|--------|-----------------|-----------|
| Goal | Rank in search results | Get cited in AI responses |
| Focus | Keywords + backlinks | Semantic depth + fact-density |
| Structure | Readable by humans | Extractable by AI |
| Authority | Domain authority | Citation quality + reputation |

## Usage Examples

```bash
# Quick SEO audit
/majestic-marketing:workflows:seo-audit path/to/content.md

# E-E-A-T analysis
agent majestic-marketing:seo:authority-builder

# Optimize for LLM citation
agent majestic-marketing:seo:llm-optimizer

# Generate brand names
agent majestic-marketing:branding:namer

# 30-day content calendar
skill majestic-marketing:content-calendar
```

[[Home]] | [[Getting-Started]]
