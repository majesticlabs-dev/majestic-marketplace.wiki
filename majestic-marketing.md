# majestic-marketing

Marketing and SEO tools for Claude Code. Includes 15 specialized agents, 4 commands, and 31 skills.

> **New:** See the [[AEO-Strategy-Guide]] for the complete Answer Engine Optimization workflow.

## Installation

```bash
claude /plugin install majestic-marketing
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| **Create project style guide** | `/majestic:style-guide:new` |
| **Verify content claims** | `agent fact-checker` |
| **Complete AEO workflow** | `/majestic-marketing:workflows:aeo-workflow` |
| Quick SEO audit | `/majestic-marketing:workflows:seo-audit` |
| Comprehensive content check | `/majestic-marketing:workflows:content-check` |
| Optimize for AI citation | `agent llm-optimizer` |
| Build brand authority | `agent authority-builder` |
| Generate brand names | `agent namer` |
| Measure AEO performance | `skill aeo-scorecard` |
| Create sales page | `skill sales-page` |
| Design email nurture | `skill email-nurture` |
| Build content calendar | `skill content-calendar` |

## Agents

### branding
| Agent | Description |
|-------|-------------|
| `namer` | Generate category-defining brand names |

### content
| Agent | Description |
|-------|-------------|
| `fact-checker` | Verify marketing claims and return accuracy score |

### Traditional SEO
| Agent | Description |
|-------|-------------|
| `authority-builder` | E-E-A-T analysis and optimization |
| `cannibalization-detector` | Keyword overlap detection |
| `content-auditor` | Content quality audit |
| `content-planner` | Topic clusters, content calendar, and buyer persona × journey grids |
| `content-refresher` | Identify outdated content |
| `content-writer` | SEO-optimized content creation |
| `keyword-strategist` | Keyword density, LSI, semantic optimization |
| `meta-optimizer` | Meta titles, descriptions, URLs |
| `snippet-hunter` | Featured snippet optimization |
| `structure-architect` | Header hierarchy, schema, internal linking |

### GEO/AEO (AI Visibility)
| Agent | Description |
|-------|-------------|
| `entity-builder` | Brand entity optimization, AI citation sources, feature-specific reviews |
| `llm-optimizer` | 7-step AEO checklist, query fan-out, content chunking |
| `schema-architect` | Schema.org and llms.txt implementation |

## Commands

| Command | Description |
|---------|-------------|
| `/majestic:style-guide:new` | Create project style guide interactively |
| `workflows:aeo-workflow` | Complete AEO workflow - strategy to measurement |
| `workflows:content-check` | Comprehensive content check for SEO and AI |
| `workflows:seo-audit` | Quick SEO audit with recommendations |

## Skills

### Content & Copy
| Skill | Description |
|-------|-------------|
| `brand-voice` | Codify brand voice into reusable style guide |
| `content-atomizer` | Transform long-form content into platform-ready assets |
| `content-calendar` | 30-day content calendar with viral ideas |
| `content-optimizer` | Content optimization workflow |
| `content-writer` | Articles with outline-first workflow |
| `copy-editor` | Review and edit for grammar and style |
| `hook-writer` | Attention-grabbing hooks |
| `language` | Sales Safari methodology for customer language research |
| `linkedin-content` | LinkedIn content with algorithm optimization |
| `newsletter` | Email newsletter strategy and templates |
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
| `lead-magnet` | Lead magnet creation and optimization |
| `market-research` | Comprehensive research with web data |
| `marketing-playbook` | Marketing playbook templates |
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

### GEO/AEO (AI Visibility)
| Skill | Description |
|-------|-------------|
| `aeo-scorecard` | AEO measurement framework with 4 key metrics |

## SEO vs GEO vs AEO

| Aspect | Traditional SEO | GEO/AEO Focus |
|--------|-----------------|---------------|
| Goal | Rank in search results | Get cited in AI responses |
| Focus | Keywords + backlinks | Semantic depth + fact-density |
| Structure | Readable by humans | Extractable by AI |
| Authority | Domain authority | Citation quality + reputation |
| Measurement | Rankings, traffic | AI visibility, share of voice, citations |

## AEO (Answer Engine Optimization)

### 7-Step On-Page Checklist

The `llm-optimizer` agent applies this checklist:

1. **Put the Answer First** - Direct answer in first sentence
2. **Go One Click Deeper** - Context/definitions for credibility
3. **Reference Original Data** - Proprietary stats and case studies
4. **Include FAQ Section** - 3+ fan-out sub-questions answered
5. **Add Structure** - Bullets, tables, explicit headers
6. **"Taco Bell Test"** - Each section stands alone (chunking)
7. **Tie Back to Product** - Connect educational content to brand

### AI Citation Strategy

The `entity-builder` agent now focuses on:

- **Mentions > Backlinks** - Contextual mentions matter more than hyperlinks for AEO
- **Citation Source Targeting** - Find which sites AI cites for your queries (XFunnel)
- **Feature-Specific Reviews** - Encourage reviewers to mention specific features
- **Human-First Channels** - YouTube, newsletters, LinkedIn for training data

### AEO Scorecard Metrics

The `aeo-scorecard` skill teaches four key metrics:

| Metric | Definition | Target |
|--------|------------|--------|
| **AI Visibility** | Are you recommended for priority queries? | 60%+ |
| **AI Share of Voice** | Your mentions vs. competitors | Match SEO share |
| **AI Citations** | Is YOUR site the source? | 30%+ |
| **Referral Demand** | Traffic from AI (via survey) | Trend growth |

### Buyer Persona × Journey Grid

The `content-planner` agent now builds 3×4 content grids:

| Journey Stage | Persona A | Persona B | Persona C |
|---------------|-----------|-----------|-----------|
| **Awareness** | "How do I...?" | "What is...?" | "Why does...?" |
| **Consideration** | "Best tools for..." | "Compare X vs Y" | "How to choose..." |
| **Evaluation** | "[Product] features" | "[Product] vs [Competitor]" | "[Product] pricing" |
| **Decision** | "Can [Product] do...?" | "[Product] ROI" | "Implementation..." |

## Usage Examples

```bash
# Create project style guide (interactive)
/majestic:style-guide:new

# Verify marketing claims for accuracy
agent majestic-marketing:content:fact-checker

# Quick SEO audit
/majestic-marketing:workflows:seo-audit path/to/content.md

# E-E-A-T analysis
agent majestic-marketing:seo:authority-builder

# Optimize for LLM citation (with 7-step AEO checklist)
agent majestic-marketing:seo:llm-optimizer

# Build AI citation sources and entity presence
agent majestic-marketing:seo:entity-builder

# Plan content with buyer persona × journey grid
agent majestic-marketing:seo:content-planner

# Generate brand names
agent majestic-marketing:branding:namer

# Learn AEO measurement framework
skill majestic-marketing:aeo-scorecard

# 30-day content calendar
skill majestic-marketing:content-calendar
```

[[Home]] | [[Getting-Started]]
