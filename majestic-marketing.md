# majestic-marketing

Marketing and SEO tools for Claude Code. Includes 15 specialized agents, 6 commands, and 42 skills.

> **New:** See the [[AEO-Strategy-Guide]] for the complete Answer Engine Optimization workflow.

## Installation

```bash
claude /plugin install majestic-marketing
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| **Don't know where to start** | `/majestic-marketing:start` |
| **Create project style guide** | `/majestic:style-guide:new` |
| **Write SEO content** | `skill seo-content` |
| **Write conversion copy** | `skill direct-response-copy` |
| **Build email sequences** | `skill email-sequences` |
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

---

## The Marketing Orchestrator

### `/majestic-marketing:start`

**The entry point when you don't know where to start.**

Acts as a "fractional CMO in a box" — asks qualifying questions, diagnoses your situation, and routes you to the right skill(s) in the right sequence.

#### When to Use

- "I need to do marketing but where do I start?"
- "Which skill should I run first?"
- "My marketing isn't working, what should I fix?"
- Vague goals like "I need more leads" or "I need content"

#### How It Works

1. **Asks qualifying questions:**
   - What's your goal? (traffic / leads / conversions / authority / launch)
   - What do you already have? (voice, positioning, landing pages, etc.)
   - What's your timeline? (today / this week / long term)

2. **Routes based on answers:**

| Goal | Skill Sequence |
|------|----------------|
| Get found online | `keyword-research` → `seo-content` → `content-atomizer` |
| Build email list | `lead-magnet` → `direct-response-copy` → `email-sequences` |
| Convert visitors | `positioning-angles` → `direct-response-copy` |
| Build authority | `brand-voice` → `newsletter` OR `seo-content` |
| Launch something | Full launch sequence |

3. **Outputs a roadmap** with step-by-step recommendations

#### Skill Dependencies

```
FOUNDATION (do first if missing)
├── brand-voice (how you sound)
└── positioning-angles (how you're different)

STRATEGY (builds on foundation)
├── keyword-research (what to write)
└── lead-magnet (what to give away)

EXECUTION (requires strategy)
├── seo-content (needs keywords)
├── direct-response-copy (needs positioning, voice)
├── newsletter (needs voice)
└── email-sequences (needs lead-magnet, positioning)

DISTRIBUTION
└── content-atomizer (needs content to atomize)
```

#### Pre-Built Workflows

| Situation | Sequence |
|-----------|----------|
| **Starting From Zero** | brand-voice → positioning-angles → keyword-research → lead-magnet → direct-response-copy → newsletter |
| **I Need Leads** | positioning-angles → lead-magnet → direct-response-copy → email-sequences |
| **I Need Content Strategy** | brand-voice → keyword-research → seo-content (repeat) |
| **I'm Launching Something** | positioning-angles → lead-magnet → direct-response-copy → email-sequences → newsletter |
| **Starting a Newsletter** | brand-voice → positioning-angles → newsletter |
| **Marketing Isn't Working** | Audit with positioning-angles → compare to direct-response-copy principles → identify weakest link |

---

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
| `/majestic-marketing:start` | **Marketing orchestrator** — routes you to the right skills based on your goals |
| `/majestic:style-guide:new` | Create project style guide interactively |
| `workflows:aeo-workflow` | Complete AEO workflow - strategy to measurement |
| `workflows:brand-audit` | Brand audit and recommendations |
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
| `direct-response-copy` | **NEW** — Conversion copy with internet-native voice. Headlines, CTAs, landing pages, emails |
| `hook-writer` | Attention-grabbing hooks |
| `language` | Sales Safari methodology for customer language research |
| `linkedin-content` | LinkedIn content with algorithm optimization |
| `newsletter` | Email newsletter strategy and templates |
| `power-words` | Emotional trigger words from 18 categories |
| `seo-content` | **NEW** — SEO-optimized content that ranks AND reads human. AI detection avoidance |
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
| `keyword-research` | SEO keyword research and clustering |
| `landing-page-builder` | Structured landing page copy |
| `lead-magnet` | Lead magnet concepts with hooks, bridges, and 7 hook generators |
| `market-research` | Comprehensive research with web data |
| `marketing-playbook` | Marketing playbook templates |
| `marketing-strategy` | Interactive strategy builder |
| `positioning-angles` | Find differentiated positioning angles |
| `sales-page` | High-converting sales page templates |
| `traffic-magnet` | Organic traffic acquisition |
| `value-prop-sharpener` | Refine value propositions |

### Acquisition & Retention
| Skill | Description |
|-------|-------------|
| `case-study-writer` | Customer case studies |
| `email-nurture` | Automated email sequences |
| `email-sequences` | **NEW** — Welcome, nurture, conversion, launch, re-engagement sequences with full copy |
| `google-ads-strategy` | Google Ads campaigns |
| `retention-system` | Customer retention with health scoring |

### GEO/AEO (AI Visibility)
| Skill | Description |
|-------|-------------|
| `aeo-scorecard` | AEO measurement framework with 4 key metrics |
| `seo-audit` | Comprehensive SEO and GEO audit |

---

## New Skills Deep Dive

### `seo-content`

Creates SEO-optimized content that ranks AND reads like a human wrote it.

**Features:**
- SERP analysis and gap identification
- Content briefs with keyword targeting
- AI detection avoidance (word/phrase/structure tells)
- E-E-A-T signal checklist
- Featured snippet optimization
- Multiple content types: Pillar Guide, How-To, Comparison, Listicle

**Workflow:**
```
RESEARCH → BRIEF → OUTLINE → DRAFT → HUMANIZE → OPTIMIZE → REVIEW
```

### `direct-response-copy`

Writes conversion copy with internet-native voice—sounds like a person, not a marketing team.

**Features:**
- Headline formulas (Story, Specificity, Question, Transformation, etc.)
- Opening line patterns (Direct Challenge, Story, Confession, etc.)
- Pain quantification ("22+ hours of headaches")
- The "So What?" chain (feature → functional → financial → emotional)
- Internet-native voice markers
- AI tells to avoid
- Full landing page sequence (Hook → Problem → Agitate → Credibility → Solution → Proof → CTA)

### `email-sequences`

Builds complete email sequences that convert subscribers into customers.

**Sequence Types:**
| Sequence | Purpose | Length |
|----------|---------|--------|
| Welcome | Deliver value, build relationship | 5-7 emails |
| Nurture | Provide value, build trust | 4-6 emails |
| Conversion | Sell the product | 4-7 emails |
| Launch | Time-bound campaign | 6-10 emails |
| Re-engagement | Win back cold subscribers | 3-4 emails |

**Welcome Sequence Framework:**
```
Email 1: DELIVER — Give them what they came for
Email 2: CONNECT — Share your story, build rapport
Email 3: VALUE — Teach something useful (quick win)
Email 4: VALUE — Teach something else (authority)
Email 5: BRIDGE — Show what's possible with more help
Email 6: SOFT PITCH — Introduce the offer gently
Email 7: DIRECT PITCH — Make the ask
```

---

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
# Don't know where to start? Use the orchestrator
/majestic-marketing:start

# Create project style guide (interactive)
/majestic:style-guide:new

# Write SEO content that ranks
skill majestic-marketing:seo-content

# Write conversion copy
skill majestic-marketing:direct-response-copy

# Build email welcome sequence
skill majestic-marketing:email-sequences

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
