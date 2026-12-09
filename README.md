# Third-Party Event Pipeline Estimator

An interactive, client-side forecasting tool that estimates the new pipeline a B2B team could generate by sponsoring a third-party industry conference. It combines sponsorship-footprint engagement assumptions with two years of historical Sumo Logic funnel conversion rates.

- **Stack:** React 19 · TypeScript · Vite · Tailwind CSS v4 · Lucide icons · pdf-lib
- **Hosting:** static files only. No backend, database, login or API keys.
- **Fonts:** Archivo, Inter and IBM Plex Mono (SIL Open Font License), loaded from Google Fonts

---

## 1. Run it locally

You need **Node.js 20.19+** (22 LTS recommended). Check with `node -v`.

```bash
cd event-pipeline-estimator
npm install        # first time only
npm run dev        # opens http://localhost:5173
```

Other scripts:

| Command | What it does |
| --- | --- |
| `npm test` | Runs the model tests (default = $1,088,000, every footprint, every activation, the cap, conversions, NaN/negative guards) |
| `npm run typecheck` | Strict TypeScript check |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serves the production build locally |

---

## 2. Deploy publicly (free)

### Option A: Vercel (recommended)

1. Create a free account at [vercel.com](https://vercel.com) (sign in with GitHub).
2. Push this folder to a new GitHub repository:
   ```bash
   git init && git add . && git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<you>/event-pipeline-estimator.git
   git push -u origin main
   ```
3. In Vercel: **Add New → Project → Import** the repository. Vercel reads `vercel.json` (framework **Vite**, build `npm run build`, output `dist`), so you can accept the defaults.
4. Click **Deploy**. You'll get a URL like `event-pipeline-estimator.vercel.app`.
5. Optional: **Settings → Domains** to add a custom domain such as `pipeline.yourname.com`.

No-GitHub alternative: `npm i -g vercel`, then run `vercel` (preview) and `vercel --prod` from this folder.

### Option B: Netlify

1. Create a free account at [netlify.com](https://netlify.com).
2. **Fastest:** run `npm run build`, then drag the `dist/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
3. **With auto-deploys:** **Add new site → Import an existing project → GitHub**. `netlify.toml` sets the build command and publish folder.

### Any other static host

Run `npm run build` and upload the contents of `dist/`. Asset paths are relative (`base: './'`), so the build also works from a sub-folder such as `yoursite.com/tools/pipeline/`.

---

## 3. Update the calculator later

All model numbers and copy live in two files:

| To change… | Edit |
| --- | --- |
| Sponsorship base rates, activation uplifts, 25% cap, historical conversion defaults, default attendees / deal size | `src/lib/model.ts` |
| Methodology text, disclaimer, estimate note (used on the page **and** in the PDF / copied summary) | `src/lib/content.ts` |
| Hero copy | `src/components/Hero.tsx` |
| Colors and fonts | `@theme` block in `src/index.css` (plus the font `<link>` in `index.html`) |
| PDF layout | `src/lib/pdf.ts` |

After a change, run `npm test` (update the expected values in `tests/model.test.ts` if you changed a default on purpose), then commit and push. Vercel or Netlify will redeploy automatically.

---

## 4. Link or embed it from your portfolio

**Link (best experience):** a "Launch the estimator →" button to your deployed URL, opening in a new tab.

**Embed with an iframe:**

```html
<iframe
  src="https://event-pipeline-estimator.vercel.app"
  title="Third-Party Event Pipeline Estimator"
  style="width:100%; height:1100px; border:0;"
  loading="lazy"
></iframe>
```

Notes for embedding:
- The page is long, so give the iframe a generous height (or link out on mobile).
- PDF download works inside an iframe. **Copy to clipboard** needs the iframe to allow it: add `allow="clipboard-write"` to the iframe tag.
- Some site builders (Squarespace, Webflow, Framer, WordPress) have an "Embed / Custom code" block. Paste the snippet there.

---

## 5. How it works

```
Engagement rate     = footprint base + selected activation uplifts   (capped at 25%)
Engaged attendees   = attendees × engagement rate
MQLs                = engaged × engagement→MQL %
Sales meetings      = MQLs × MQL→meeting %
Opportunities       = meetings × meeting→opportunity %
New pipeline        = opportunities × average opportunity value
```

- One function, `calculateForecast()` in `src/lib/model.ts`, drives the results, the scenario table, the PDF and the copied summary, so they can never disagree.
- Intermediate values are kept at full precision. Counts are rounded only for display, which is why the default shows **22 opportunities** but **$1,088,000** (21.76 × $50,000) rather than $1,100,000.
- Inputs are sanitized (no negatives, no NaN/Infinity), conversion rates are clamped to 0–100%, attendees to 1–10,000,000 and deal size to $1B.

### Project structure

```
src/
  lib/model.ts          calculation engine + all assumptions
  lib/format.ts         currency / count / % formatting
  lib/content.ts        shared methodology & disclaimer copy
  lib/summary.ts        clipboard summary
  lib/pdf.ts            PDF export (pdf-lib, loaded on demand)
  hooks/useAnimatedNumber.ts
  components/           Hero, NumberField, SponsorshipSelector, ActivationToggles,
                        EngagementReadout, ConversionControl, Results,
                        ScenarioComparison, Methodology, LiveBar, SectionHeader
  App.tsx               state + layout
tests/model.test.ts     model tests (Node's built-in test runner)
```

### Accessibility

Native radio and checkbox inputs (full keyboard support, arrow keys in the footprint group), labelled fields and sliders, a skip link, visible focus rings, live-region announcements for the pipeline figure, copy/download/reset, and `prefers-reduced-motion` support.

---

*Sponsorship engagement rates and activation uplifts are illustrative planning assumptions, not validated coefficients. This tool is independently presented and is not officially endorsed by Sumo Logic.*

## Outreach engagement measurement (Phase 3)

After the page view, the outreach tracker (`public/outreach.js`) also sends `engagement` messages for the same visit: cumulative measures for the current page load, so the Apps Script can tell a person reading from a link scanner. The Apps Script records and classifies them (Phase 2) but they never send an email by themselves, and the action-based notifications are unchanged. Only visitors who arrived on an outreach link are measured.

| Field | Meaning |
| --- | --- |
| `page_id`, `seq` | Random id for this page load; `seq` goes up with every message that carries a change. Duplicates are never sent. |
| `active_s` | Seconds the page was visible and the window focused. Hidden tabs, blurred windows, frozen or sleeping pages add nothing (gaps over 3 s are clipped). |
| `engaged_s` | The part of `active_s` within 10 s of a trusted input. Never more than `active_s`. |
| `trusted` | Count of trusted (`isTrusted`) pointer, touch, keyboard, wheel and assistive-technology click inputs, at most one per 250 ms (wheel: one per second), capped at 1000. Script-dispatched events are not trusted and never count. |
| `scroll` | Furthest scroll position reached, 0-100, as the share of the scrollable distance travelled. Counts only while trusted input is in progress or ended under 3 s ago, so a script calling `scrollTo()` does not count. |
| `auto` | Only when found: `webdriver`, `headless`, `bot_ua` or `other`. The user agent is tested in the browser and never sent. |

Messages go out at 5, 15, 30 and 60 active seconds, then every minute, and when the tab is hidden or the page is left (`sendBeacon`), at most 40 per page load. Nothing is collected about what was typed or where the pointer was.

**Rollback switch.** In `makeOutreach`, set `ENGAGEMENT_ON = false` (in `assets/site.js` of the portfolio and in `public/outreach.js` of both demos) to stop all engagement measurement and send exactly what was sent before Phase 3. A page can also set `window.DS_ENGAGEMENT_OFF = true` before the script loads. Measurement is also skipped, with no listeners attached, when the visitor has opted out of outreach tracking or engagement measurement, or the browser sends Global Privacy Control or Do Not Track.

**Privacy choices (notice-and-opt-out).** A script in the page head, `privacy-gate.js`, decides which of GA4, Microsoft Clarity, outreach tracking and engagement measurement may run. All four are on by default and there is no banner or prompt; the footer link "Privacy & Tracking Choices" opens `/privacy`, where a visitor can turn each off. Global Privacy Control and Do Not Track turn all four off automatically. The choice is kept for 12 months in the `ds_privacy` cookie, set by `/api/privacy` on the portfolio and shared with both demo sites. On `utm_campaign=outreach` links the recipient number is removed from the address bar before GA4 and Clarity load and is passed only to the outreach tracker. See `docs/privacy-and-tracking.md` in the portfolio repository for details and the remaining compliance risks. Configured retention: GA4 event and user data 2 months; Clarity strict masking with `utm_content` masked, 30 days for regular recordings, up to 9 months for selected recordings and 9 months for heatmaps. The 12-month limit on the outreach Google Sheet is a proposal only and is not enforced; the privacy notice says so.

**Tests.** ``npm test` runs the model tests and then `npm run test:outreach` (`node --test tests/outreach-engagement.node-test.mjs tests/privacy-gate.node-test.mjs`)`. The suite includes a sync test: it fingerprints `makeOutreach` and fails when the three copies (portfolio `assets/site.js`, planning demo and estimator `public/outreach.js`) differ. If you change one on purpose, change all three and update `SYNC_FINGERPRINT` in all three tests.
