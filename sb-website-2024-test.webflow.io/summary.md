# Regression check: sb-website-2024-test.webflow.io

Run 2026-11-30 against https://sb-website-2024-test.webflow.io, at desktop and mobile sizes. [Open the run](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/actions/runs/46489429860) for the full side-by-side report.

**5 differences from the baseline, on 2 pages: about, careers.**

- Tests passed: 63
- Tests failed: 5
- Passed only on a second try: 0
- Skipped: 6

A difference is not always a fault. A content edit is expected to change the page it was made on. A difference on a page nobody meant to change is the one to look into.

## What differs

| Page | Size | Check | What changed |
|---|---|---|---|
| about | desktop | behaviour | 2 lines no longer present, 2 new. |
| about | mobile | behaviour | 2 lines no longer present, 2 new. |
| about | mobile | screenshot | The page looks different from the baseline screenshot. |
| careers | desktop | screenshot | The page looks different from the baseline screenshot. |
| careers | mobile | screenshot | The page looks different from the baseline screenshot. |

## Skipped

A test is skipped when the feature it checks is not on the site being tested.

- rotating-word carousel keeps moving (desktop)
- rotating-word carousel keeps moving (mobile)
- history timeline scrolls when dragged (mobile)
- physics bubbles are drawn (mobile)
- job postings list scrolls when dragged (desktop)
- job postings list scrolls when dragged (mobile)

## Differences in detail

### about, desktop: behaviour

Compare: [what the site produced](data/desktop/about-behaviour-actual.json) · [the baseline](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/blob/4159bf260b6e006a1925b4afbeca8274b6520bca/baseline/desktop/about-behaviour.json)

Lines starting with `-` were in the baseline and are gone. Lines starting with `+` are new.

```diff
- "total": 26,
- "revealed": 26
+ "total": 27,
+ "revealed": 27
```

### about, mobile: behaviour

Compare: [what the site produced](data/mobile/about-behaviour-actual.json) · [the baseline](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/blob/4159bf260b6e006a1925b4afbeca8274b6520bca/baseline/mobile/about-behaviour.json)

Lines starting with `-` were in the baseline and are gone. Lines starting with `+` are new.

```diff
- "total": 26,
- "revealed": 26
+ "total": 27,
+ "revealed": 27
```

### about, mobile: screenshot

Changed areas are highlighted in red.

![about at mobile size, changed areas highlighted](images/mobile/about-diff.png)

Compare: [how it looks now](images/mobile/about-actual.png) · [the baseline](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/blob/4159bf260b6e006a1925b4afbeca8274b6520bca/baseline/mobile/about.png)

### careers, desktop: screenshot

Changed areas are highlighted in red.

![careers at desktop size, changed areas highlighted](images/desktop/careers-diff.png)

Compare: [how it looks now](images/desktop/careers-actual.png) · [the baseline](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/blob/4159bf260b6e006a1925b4afbeca8274b6520bca/baseline/desktop/careers.png)

### careers, mobile: screenshot

Changed areas are highlighted in red.

![careers at mobile size, changed areas highlighted](images/mobile/careers-diff.png)

Compare: [how it looks now](images/mobile/careers-actual.png) · [the baseline](https://github.com/SandboxIncDevelopment/Sandbox-Website-Custom-Code-And-Testing/blob/4159bf260b6e006a1925b4afbeca8274b6520bca/baseline/mobile/careers.png)
