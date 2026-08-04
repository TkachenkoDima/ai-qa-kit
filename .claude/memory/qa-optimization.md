---
name: QA optimization
description: 'QA report optimization: generate-report.js, base64 screenshot embedding, HTTP server, page objects, workflow tips.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# QA Optimization & Speed Improvements

Tools and techniques to make QA testing **significantly faster** by automating repetitive tasks.

All output lives inside the run's **session folder** at
`tests/qa-sessions/<kind>/<id>/` (see `qa-manual-tester` agent
for session-folder resolution). Throughout this doc:

```bash
SESSION="tests/qa-sessions/<kind>/<id>"   # resolved at the start of the run
```

Each session contains `report.html`, `report.json`, `runlog.json`,
`meta.json`, and `artifacts/` (screenshots, traces).

## Quick Start Workflow

**Full test cycle in 3 commands:**

```bash
# 1. Generate report from JSON data (fast!)
node tests/helpers/generate-report.js tests/helpers/test-data.json "$SESSION/report.html"

# 2. Embed screenshots as base64 (one-liner)
for img in "$SESSION/artifacts/"*.png; do \
  filename=$(basename "$img"); \
  placeholder="SCREENSHOT_PLACEHOLDER_${filename}"; \
  base64_data=$(base64 -i "$img" | tr -d '\n'); \
  sed -i '' "s|${placeholder}|${base64_data}|g" "$SESSION/report.html"; \
done

# 3. Serve and open report (one-liner)
cd "$SESSION" && lsof -ti:8787 | xargs kill -9 2>/dev/null; \
python3 -m http.server 8787 > /dev/null 2>&1 & SERVER_PID=$!; \
sleep 2 && echo $SERVER_PID > /tmp/http-server-qa.pid && \
open "http://localhost:8787/report.html"
```

## Helper Tools

### 1. `generate-report.js` — Fast HTML Report Generation

Instead of manually writing HTML, create a JSON file with test data and generate the report automatically.

**Usage:**

```bash
node tests/helpers/generate-report.js <input.json> <output.html>

# Example (writing into the session folder):
node tests/helpers/generate-report.js tests/helpers/test-data.json "$SESSION/report.html"
```

**JSON structure:** See `tests/helpers/test-data-example.json` for complete example.

**Benefits:** 10x faster than writing HTML manually, no HTML syntax errors, consistent formatting, easy to version control.

### 2. Embed Screenshots as Base64

```bash
HTML_FILE="$SESSION/report.html"
SCREENSHOTS_DIR="$SESSION/artifacts"

for img in ${SCREENSHOTS_DIR}/*.png; do \
  filename=$(basename "$img"); \
  placeholder="SCREENSHOT_PLACEHOLDER_${filename}"; \
  base64_data=$(base64 -i "$img" | tr -d '\n'); \
  sed -i '' "s|${placeholder}|${base64_data}|g" "${HTML_FILE}"; \
done
```

**How it works:** JSON references screenshots by filename → generator creates placeholders → this script replaces placeholders with actual base64 data.

### 3. Serve Report in Browser

```bash
cd "$SESSION" && \
lsof -ti:8787 | xargs kill -9 2>/dev/null; \
python3 -m http.server 8787 > /dev/null 2>&1 & SERVER_PID=$!; \
sleep 2 && echo $SERVER_PID > /tmp/http-server-qa.pid && \
open "http://localhost:8787/report.html" && \
echo "Report: http://localhost:8787/report.html"
```

**To stop the server:** `kill $(cat /tmp/http-server-qa.pid)` or `lsof -ti:8787 | xargs kill -9`

## Page Objects

Reusable page object files contain selectors, actions, and test scenarios for common flows.

**Location:** `tests/page-objects/`

```typescript
import { FeaturePage } from './tests/page-objects/feature-name.page';

const nameInput = FeaturePage.selectors.nameInput;
const testData = FeaturePage.generateTestData('Draft');
const steps = FeaturePage.scenarios.testUnsavedChangesWarning();
```

## Workflow Optimization Tips

### Tip 1: Write Test Data in JSON First

1. **During testing:** Collect results in JSON format
2. **After testing:** Run `generate-report.js` to create HTML
3. **Embed images:** Run the screenshot embedding loop
4. **View:** Run the server one-liner

### Tip 2: Use Screenshot Placeholders

```bash
browser_take_screenshot filename="bug-001-description.png"
```

Then in JSON: `"screenshot": "bug-001-description.png"`. The embed script handles the rest.

### Tip 3: Reuse Page Objects for Test Plans

Copy test steps from page objects into your test plan instead of writing from scratch.

### Tip 4: One-Liner Complete Test Cycle

```bash
# $SESSION resolved at session start, e.g.
# tests/qa-sessions/PROJ-1234/2026-02-17T11-12
HTML_FILE="$SESSION/report.html" && \
node tests/helpers/generate-report.js tests/helpers/feature-data.json "$HTML_FILE" && \
for img in "$SESSION/artifacts/"*.png; do \
  filename=$(basename "$img"); \
  placeholder="SCREENSHOT_PLACEHOLDER_${filename}"; \
  base64_data=$(base64 -i "$img" | tr -d '\n'); \
  sed -i '' "s|${placeholder}|${base64_data}|g" "$HTML_FILE"; \
done && \
cd "$SESSION" && \
lsof -ti:8787 | xargs kill -9 2>/dev/null; \
python3 -m http.server 8787 > /dev/null 2>&1 & \
sleep 2 && open "http://localhost:8787/report.html"
```

## Common Optimization Patterns

### Pattern 1: Collect Test Data in Markdown, Convert to JSON

```markdown
## AC-001: PASS
Description field is optional. Verified no errors when left empty.

## AC-017: FAIL
Expected: Confirmation popup
Actual: No warning shown
Bug: BUG-001
Screenshot: bug-001.png
```

### Pattern 2: Template JSON Files

```bash
tests/helpers/
  template-form-testing.json
  template-crud-flow.json
  template-navigation.json
```

### Pattern 3: Batch Screenshot Encoding (across all sessions)

```bash
# Walks every session under tests/qa-sessions/ and embeds
# its screenshots into its own report.html.
for session_dir in tests/qa-sessions/*/*/; do
  html_file="$session_dir/report.html"
  artifacts_dir="$session_dir/artifacts"
  [ -f "$html_file" ] || continue
  [ -d "$artifacts_dir" ] || continue
  for img in "$artifacts_dir"/*.png; do
    [ -f "$img" ] || continue
    filename=$(basename "$img")
    placeholder="SCREENSHOT_PLACEHOLDER_${filename}"
    base64_data=$(base64 -i "$img" | tr -d '\n')
    sed -i '' "s|${placeholder}|${base64_data}|g" "$html_file"
  done
  echo "Embedded screenshots for: $session_dir"
done
```

## Performance Comparison

| Task                       | Manual Method     | Optimized Method   | Time Saved |
| -------------------------- | ----------------- | ------------------ | ---------- |
| Write HTML report          | 10-15 min         | 30 sec (JSON)      | **95%**    |
| Encode 5 screenshots       | 5 min (manual)    | 10 sec (script)    | **97%**    |
| Start server + open report | 1-2 min           | 5 sec (script)     | **92%**    |
| **Total test cycle**       | **15-20 minutes** | **1-2 minutes**    | **90%**    |

## Troubleshooting

### "No such file or directory" when running commands

Ensure you're in the project root: `pwd` and `ls tests/helpers/generate-report.js`

### Screenshots not embedding

Verify filenames in JSON match actual PNG files. Placeholder format must be exact: `SCREENSHOT_PLACEHOLDER_<filename>.png`

### `sed` command error

macOS (BSD sed): `sed -i '' "s|pattern|replacement|g" file.html`
Linux (GNU sed): `sed -i "s|pattern|replacement|g" file.html`

### Port 8787 already in use

`lsof -ti:8787 | xargs kill -9` — the server one-liner includes automatic cleanup at the start.
