# Browser Automation

Two approaches to browser automation in Claude Code: **majestic-browser** (real browser control) and **dev-browser** (programmable automation). Choose based on your use case.

## Quick Comparison

| Feature | majestic-browser | dev-browser |
|---------|------------------|-------------|
| **Architecture** | CLI commands via CDP | Server + TypeScript scripts |
| **Browser** | Your installed Chrome/Brave/Edge | Bundled Chromium (Playwright) |
| **Profile** | Your real cookies & logins | Persistent but separate profile |
| **Bot Detection** | Bypasses (identical fingerprint) | Standard automation flags |
| **State** | Stateless commands | Pages persist across scripts |
| **Best For** | Scraping, authenticated tasks | Complex workflows, testing |

## When to Use Which

### Use majestic-browser when:
- Scraping sites with Cloudflare or bot detection
- Automating tasks on sites you're already logged into
- Testing with your real browser extensions
- Quick, one-off interactions
- You need identical fingerprint to your normal browsing

### Use dev-browser when:
- Building complex multi-step workflows
- Form filling and interactive automation
- Local development testing (localhost apps)
- You need programmatic element discovery (ARIA snapshots)
- Full Playwright API access is needed
- Pages need to persist state between operations

---

## majestic-browser

Real browser control via Chrome DevTools Protocol (CDP). Uses your actual installed browser with your profile.

### Installation

```bash
claude /plugin install majestic-browser
```

### Quick Start

```bash
# Start browser with CDP enabled
bunx browser-cdp start

# Start Brave instead of Chrome
bunx browser-cdp start brave

# Navigate
bunx browser-cdp nav https://example.com

# Take screenshot
bunx browser-cdp screenshot

# Run JavaScript
bunx browser-cdp eval 'document.title'

# Interactive element picker
bunx browser-cdp pick "Select the login button"

# Performance insights
bunx browser-cdp insights

# Full Lighthouse audit
bunx browser-cdp lighthouse

# Close browser
bunx browser-cdp close
```

### Key Commands

| Command | Description |
|---------|-------------|
| `start [browser]` | Start browser (chrome, brave, edge) |
| `start --isolated` | Fresh profile without cookies |
| `start --profile=Work` | Use specific browser profile |
| `nav URL` | Navigate current tab |
| `nav URL --new` | Open in new tab |
| `eval 'JS'` | Run JavaScript and return result |
| `dom` | Capture full DOM HTML |
| `screenshot` | Save screenshot |
| `pick "prompt"` | Interactive element picker |
| `console --reload` | Reload and capture console |
| `insights` | Performance metrics |
| `lighthouse` | Full Lighthouse audit |

### Configuration (optional)

In `.agents.yml`:

```yaml
browser:
  type: brave       # chrome, brave, or edge
  debug_port: 9222  # CDP port
```

---

## dev-browser

Server-based automation with persistent state. Uses Playwright with a separate Chromium instance.

### Installation

dev-browser is part of [amp-skills](https://github.com/SawyerHood/amp-skills). Install to the Amp config directory:

```bash
# Clone or download dev-browser
mkdir -p ~/.config/amp/skills
cd ~/.config/amp/skills

# Option A: Clone from amp-skills repo
git clone --depth 1 --filter=blob:none --sparse https://github.com/SawyerHood/amp-skills.git temp
cd temp && git sparse-checkout set dev-browser
mv dev-browser ../ && cd .. && rm -rf temp

# Option B: If you have the files locally, copy them
# cp -r /path/to/dev-browser ~/.config/amp/skills/

# Install dependencies
cd ~/.config/amp/skills/dev-browser
npm install

# Install Playwright browsers (first time only)
npx playwright install chromium
```

### Starting the Server

```bash
# Start the server (visible browser)
~/.config/amp/skills/dev-browser/server.sh &

# Or headless mode
~/.config/amp/skills/dev-browser/server.sh --headless &

# Wait for "Ready" message before running scripts
```

The server runs on port 9222 and maintains browser state between script executions.

### Profile Location

Persistent browser profile stored at:
```
~/.config/amp/skills/dev-browser/profiles/browser-data
```

Login sessions, cookies, and localStorage persist across restarts.

### Writing Scripts

All scripts run from the dev-browser directory using heredocs:

```bash
cd ~/.config/amp/skills/dev-browser && npx tsx <<'EOF'
import { connect, waitForPageLoad } from "@/client.js";

const client = await connect();
const page = await client.page("example"); // named page persists
await page.setViewportSize({ width: 1280, height: 800 });

await page.goto("https://example.com");
await waitForPageLoad(page);

console.log({ title: await page.title(), url: page.url() });
await client.disconnect(); // pages persist, client disconnects
EOF
```

### Client API

```typescript
const client = await connect();

// Page management
const page = await client.page("name");     // Get or create named page
const pages = await client.list();          // List all page names
await client.close("name");                 // Close a specific page
await client.disconnect();                  // Disconnect (pages persist)

// ARIA Snapshot - element discovery
const snapshot = await client.getAISnapshot("name");
const element = await client.selectSnapshotRef("name", "e5");

// Server info
const info = await client.getServerInfo();
```

### ARIA Snapshots

Discover page elements with accessibility tree:

```typescript
const snapshot = await client.getAISnapshot("hackernews");
console.log(snapshot);
```

Returns YAML format:
```yaml
- banner:
  - link "Hacker News" [ref=e1]
- main:
  - list:
    - listitem:
      - link "Article Title" [ref=e8]
- contentinfo:
  - textbox [ref=e10]
    - /placeholder: "Search"
```

Interact using refs:
```typescript
const element = await client.selectSnapshotRef("hackernews", "e2");
await element.click();
```

### Workflow Pattern

1. **Write a script** - one action at a time
2. **Run it** - observe output
3. **Evaluate** - check current state
4. **Decide** - continue or adjust
5. **Repeat** - until task complete

### Screenshots

```typescript
await page.screenshot({ path: "tmp/screenshot.png" });
await page.screenshot({ path: "tmp/full.png", fullPage: true });
```

### Waiting

```typescript
import { waitForPageLoad } from "@/client.js";

await waitForPageLoad(page);                    // After navigation
await page.waitForSelector(".results");         // For specific element
await page.waitForURL("**/success");            // For URL pattern
```

### Extension Mode (Advanced)

Connects to your existing Chrome instead of launching Chromium:

```bash
# Start extension relay
cd ~/.config/amp/skills/dev-browser && npm run start-extension &

# Install browser extension from:
# https://github.com/SawyerHood/dev-browser/releases
```

Only use when you need your real browser profile with dev-browser's scripting capabilities.

---

## Side-by-Side Example

### Task: Extract article titles from Hacker News

**majestic-browser:**
```bash
bunx browser-cdp start
bunx browser-cdp nav https://news.ycombinator.com
bunx browser-cdp eval 'Array.from(document.querySelectorAll(".titleline > a")).map(a => a.textContent)'
```

**dev-browser:**
```bash
cd ~/.config/amp/skills/dev-browser && npx tsx <<'EOF'
import { connect, waitForPageLoad } from "@/client.js";

const client = await connect();
const page = await client.page("hn");
await page.goto("https://news.ycombinator.com");
await waitForPageLoad(page);

const titles = await page.$$eval(".titleline > a", links =>
  links.map(a => a.textContent)
);
console.log(titles);
await client.disconnect();
EOF
```

---

## Troubleshooting

### majestic-browser

**"Browser already running without CDP"**
- Close the browser and restart with `bunx browser-cdp start`
- Or manually start browser with `--remote-debugging-port=9222`

**Bot detection triggered**
- Make sure you're using `bunx browser-cdp start` (not isolated mode)
- Your regular profile has natural browsing history

### dev-browser

**"Connection refused on port 9222"**
- Server not running. Start with `server.sh &`
- Wait for "Ready" message

**Page not found in browser contexts**
- Page may have been closed manually
- Create new page with different name

**TypeScript syntax errors in evaluate()**
- Code inside `page.evaluate()` runs in browser (no TypeScript)
- Use plain JavaScript without type annotations

[[Home]] | [[majestic-tools]]
