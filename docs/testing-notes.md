# BloodClarity - Testing Notes

## App entry flow (modal dismissal)

BloodClarity has a two-step gating flow before the dashboard is accessible. Automated tests and screenshot capture must handle both.

### Step 1: Onboarding tutorial wizard

After clicking "Try It Now" on the landing page, a multi-step onboarding modal appears:

- **Title:** "Welcome to BloodClarity"
- **Steps:** 4 dots (pagination indicators)
- **Dismiss:** Click "Skip tutorial" link at the bottom of the modal
- **Advance:** Click "Next >" to walk through each step

**Playwright gotcha:** There is an `sr-only` accessibility link "Skip to content" in the DOM that matches `text=Skip tutorial` loosely. When selecting the "Skip tutorial" link, filter by bounding box width > 20px to avoid clicking the hidden skip link:

```typescript
const skips = page.locator("text=Skip tutorial");
for (let j = 0; j < await skips.count(); j++) {
  const el = skips.nth(j);
  if (await el.isVisible({ timeout: 300 })) {
    const box = await el.boundingBox();
    if (box && box.width > 20) {
      await el.click();
      break;
    }
  }
}
```

### Step 2: Medical disclaimer (v2.0.0)

After dismissing the tutorial, a full-screen medical disclaimer modal appears:

- **Content:** Important limitations, "Always consult a healthcare provider", emergency notice
- **Checkbox:** "I understand and agree that BloodClarity is an educational tool, not a medical device..."
- **Button:** Greyed out as "Please Read and Accept Above" until checkbox is ticked, then changes to **"I Understand & Agree"** (red, enabled)
- **Version:** Disclaimer Version 2.0.0

**Dismissal sequence:**

```typescript
// 1. Tick the checkbox
await page.locator("input[type='checkbox']").first().check();
await page.waitForTimeout(800);

// 2. Click the now-enabled accept button
await page.locator("button:has-text('I Understand & Agree')").click();
```

### Full dismissal helper (Python/Playwright)

```python
def dismiss_bloodclarity_modals(page):
    """Get past tutorial + disclaimer to reach the dashboard."""
    for i in range(10):
        page.wait_for_timeout(1500)
        dismissed = False

        # Tutorial: Skip tutorial (filter out sr-only skip link)
        skips = page.locator("text=Skip tutorial")
        for j in range(skips.count()):
            el = skips.nth(j)
            if el.is_visible(timeout=300):
                box = el.bounding_box()
                if box and box['width'] > 20:
                    el.click()
                    dismissed = True
                    break
        if dismissed:
            continue

        # Disclaimer: tick checkbox
        checkbox = page.locator("input[type='checkbox']").first
        if checkbox.is_visible(timeout=500) and not checkbox.is_checked():
            checkbox.check()
            page.wait_for_timeout(800)

        # Disclaimer: click accept
        for text in ["I Understand & Agree", "I Understand", "Accept"]:
            btn = page.locator(f"button:has-text('{text}')").first
            if btn.is_visible(timeout=400) and btn.is_enabled():
                btn.click()
                dismissed = True
                break
        if dismissed:
            continue

        break  # No more modals
```

### Notes

- The disclaimer uses `localStorage` to remember acceptance. Clearing storage or using a fresh browser context will trigger it again.
- The tutorial also uses `localStorage`. A fresh context always shows both.
- On subsequent visits with preserved storage, neither modal appears.
- The disclaimer checkbox must be ticked before the button activates - there is no bypass.
