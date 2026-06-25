# Browser Testing with Playwright

## Failure Diagnostics

When a browser test fails, the XGD Playwright plugin automatically captures:

- **`screenshot.png`** — full-page screenshot at the moment of failure
- **`dom.html`** — complete DOM snapshot
- **`console.log`** — browser JavaScript console output

These artifacts are saved to `.xgd/artifacts/test-failures/<test_name>/`.

### Using Failure Artifacts in Fix Loops

When a failure dict includes an `artifact_dir` field, **always read the artifacts before fixing**:

1. **Read `screenshot.png`** — Claude can view this directly (multimodal). Check what actually rendered.
2. **Read `dom.html`** — inspect the actual DOM structure, element attributes, text content.
3. **Read `console.log`** — look for JavaScript errors, failed network requests, timing issues.

The screenshot often reveals the root cause instantly (e.g., a spinner still showing, a modal not opening, wrong tab selected) without needing to interpret tracebacks.

## Best Practices

### Selectors
- **Prefer semantic selectors**: `page.get_by_role("button", name="Save")`, `page.get_by_text("Dashboard")`
- **Avoid raw CSS/XPath** unless targeting structural elements (layout containers, etc.)
- **Use `data-testid`** for elements without clear semantic roles

### Waiting
- Playwright auto-waits for elements. **Do NOT add explicit sleeps.**
- Use `page.wait_for_selector()` only when waiting for dynamic content after an action
- Use `expect(locator).to_be_visible()` for assertions that need to wait

### Timeouts
- Default timeout is controlled by `BROWSER_TIMEOUT` env var (default: 30000ms)
- If a test hits "Timeout exceeded", the element likely doesn't exist — check the DOM snapshot
- Do NOT increase timeouts to fix flaky tests. Fix the underlying issue.

### Server-Sent Events (SSE)
- For tests involving real-time updates, mock the SSE endpoint
- Use a local mock server or intercept routes: `page.route("**/events", handler)`
- This prevents test flakiness from timing-dependent server responses

### Page Object Pattern
- Group related page interactions into helper modules (e.g., `tests/browser/helpers/`)
- Helpers for: tab navigation, modal interaction, CSS measurement, layout verification
- Keep helpers focused on one concern — don't create monolithic page objects

## Fixture Registration

To enable automatic failure capture, register the plugin in your conftest:

```python
# tests/conftest.py or tests/browser/conftest.py
pytest_plugins = ["xgd_source.quality.plugins.playwright.conftest_plugin"]
```

This requires no changes to individual test files — the plugin hooks into pytest's
failure reporting automatically.
