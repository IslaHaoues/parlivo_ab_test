# Parlivo: Live A/B Test of a Landing Page

A working A/B test on a live landing page: two variants, a 50/50 split, event tracking per variant and automatic deployment. Parlivo is a **fictional** language-learning brand made for this portfolio project.

> **Part of a three-project experimentation series:** [1. Find the problem: funnel teardown](https://github.com/IslaHaoues/babbel-funnel-teardown) → **2. Test a fix: live A/B test** (this one) → [3. Read the result: A/B test analysis](https://github.com/IslaHaoues/landing-page-ab-test-analysis) · [All projects](https://github.com/IslaHaoues)

**Live page:** [parlivoabtest.vercel.app](https://parlivoabtest.vercel.app)

## The question

Does showing visitors a concrete preview of their first week make them more likely to click "Get my plan"?

**Hypothesis:** Because people often decide without seeing what they will actually get (finding F1 in my [funnel teardown](https://github.com/IslaHaoues/babbel-funnel-teardown)), we believe showing a short "Your first week" plan preview above the button, for all visitors, will raise the button click rate, because the value becomes specific. We'll know when the click rate per visitor rises without the page loading more slowly.

| | Control (A) | Variant (B) |
| --- | --- | --- |
| What visitors see | Headline, subheadline, "Get my plan" button, three benefits | The same page plus a "Your first week" plan preview above the button |
| Primary metric | Click rate = visitors who clicked ÷ visitors who saw the page | Same |
| Guardrail | Page load time | Same |

### Control (A)

![Control: headline, subheadline and the "Get my plan" button](images/control.png)

### Variant (B)

![Variant: the same page with a "Your first week" plan preview above the button](images/variant.png)

## How it works

| Job | Tool | What it does here |
| --- | --- | --- |
| Build | VS Code + Claude Code | Plain HTML and CSS, plus about 20 lines of JavaScript |
| Assignment | GrowthBook | A boolean feature flag (`show-plan-preview`, default off) with an experiment rule that turns it on for 50% of visitors, assigned by a persistent visitor ID |
| Measurement | Google Analytics 4 | Two events tagged with the visitor's variant (below) |
| Deployment | Vercel | Every push to GitHub updates the live page automatically |

**Both variants live in one page.** The plan preview is in `index.html` with the `hidden` attribute. When GrowthBook assigns a visitor to the variant, a short script removes `hidden`. With no redirect, no second URL and no flicker, the preview is the only difference between the groups.

**Safe default:** if GrowthBook doesn't load (an ad blocker, say), the preview stays hidden and the visitor sees the control.

### Events

| Event | When it fires | Parameters |
| --- | --- | --- |
| `experiment_viewed` | GrowthBook assigns the visitor (via its tracking callback) | `experiment_id`, `variation_id` (0 = control, 1 = variant) |
| `cta_clicked` | The visitor clicks "Get my plan" | `experiment_id`, `variation_id` (or `unassigned` if GrowthBook didn't load) |
| `page_view` on `demo.html` | Automatic, after the click | A second count of conversions, to cross-check `cta_clicked` |

`variation_id` and `experiment_id` are registered as GA4 custom dimensions before sending traffic, so results can be split by variant.

## Checks before launch

- Confirmed that new visitors land in both variants and that each visitor keeps their variant on reload.
- Confirmed in GA4 Realtime that `experiment_viewed` arrives with both variant values.
- Confirmed the control is shown when the flag is off.

## Sample size: why this project can't produce a real result

With an assumed 10% click rate and a minimum detectable effect of 20% relative (10% → 12%), at 5% significance and 80% power, the test needs about **3,600 visitors per group, 7,200 in total** (quick estimate: n ≈ 16 × p(1 − p) ÷ δ²). This portfolio page will get a few dozen visitors, so any difference it shows will be noise.

**This project demonstrates a working test setup, not a winning variant.** With real traffic, I would run it for full weeks until it reached the planned sample size, check the 50/50 split for sample ratio mismatch, and only then compare click rates.

## What I would build next

- A three-question mini quiz, so the plan preview reflects each visitor's real answers instead of a fixed example.
- Connect GrowthBook to a data warehouse, so it calculates results and significance itself.
- The same setup works with Mixpanel in place of GA4: swap the two `gtag` event calls for Mixpanel's `track` calls.

## Files

- `index.html`: the landing page, both variants, GrowthBook and GA4 code
- `demo.html`: the page after the click; it states clearly that this is a portfolio demo
- `styles.css`: the design, mobile first
- `images/`: screenshots of the control and the variant for this README

No emails, forms or payment details are collected. The footer tells visitors that the page uses Google Analytics to count visits and clicks.
