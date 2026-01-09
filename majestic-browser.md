# majestic-browser

Real browser automation via Chrome DevTools Protocol (CDP). Control Chrome, Brave, or Edge using your actual browser profile - undetectable by bot detection.

## Installation

```bash
claude /plugin install majestic-browser
```

## Why Use Real Browser?

| Aspect | majestic-browser | Playwright/Puppeteer |
|--------|------------------|---------------------|
| Browser | Your installed browser | Bundled Chromium |
| Profile | Real cookies & logins | Fresh test profile |
| Fingerprint | Identical to you | Automation flags |
| Bot detection | Bypasses | Easily detected |

## Skills

| Skill | Description |
|-------|-------------|
| `web-browser` | Control real browsers via CDP using browser-cdp CLI |

## Quick Start

```bash
# Start browser with CDP enabled
bunx browser-cdp start

# Navigate
bunx browser-cdp nav https://example.com

# Take screenshot
bunx browser-cdp screenshot

# Run JavaScript
bunx browser-cdp eval 'document.title'

# Close browser
bunx browser-cdp close
```

## Commands

| Command | Description |
|---------|-------------|
| `start` | Start browser with CDP enabled |
| `start brave` | Start Brave (also: `chrome`, `edge`) |
| `start chrome --isolated` | Fresh profile (no cookies/logins) |
| `start brave --profile=Work` | Use specific profile |
| `nav URL` | Navigate current tab |
| `nav URL --new` | Navigate in new tab |
| `nav URL --console` | Navigate and capture console |
| `eval 'JS'` | Run JavaScript, return result |
| `dom` | Capture full DOM HTML |
| `screenshot` | Save screenshot, return path |
| `pick "prompt"` | Interactive element picker |
| `console --reload` | Reload and capture console |
| `insights` | Performance metrics (TTFB, FCP, etc.) |
| `lighthouse` | Full Lighthouse audit |
| `close` | Close browser |

## Configuration

Optional settings in `.agents.yml`:

```yaml
browser:
  type: brave       # chrome, brave, or edge (default: chrome)
  debug_port: 9222  # CDP port (default: 9222)
```

## Use Cases

- **Scraping** sites with Cloudflare or bot detection
- **Automating** tasks on sites you're already logged into
- **Testing** with real browser extensions
- **Debugging** with familiar DevTools
- **Performance audits** with Lighthouse

## Comparison with dev-browser

For complex multi-step workflows with persistent state, see [[Browser-Automation]] for comparison with dev-browser (Playwright-based alternative).

## Requirements

- Chrome, Brave, or Edge installed
- Node.js / Bun for `bunx` command

[[Home]] | [[Browser-Automation]]
