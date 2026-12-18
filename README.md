# Nexxez Decision Lab · Simulation Demo

Slide 10 of the MBA project *Ethical Dilemmas and Responsible Decision-Making in AI Customer Service*. A simple, interactive way to show how the managerial decision is simulated, why Option C is the best, and how every number is calculated.

- **1 · Situation:** the facts and assumptions behind the case.
- **2 · Compare options:** pick A, B, C or D, move the sliders, and see cost, saving, workload, jobs and the six KPIs. The "How it's calculated" panel shows every step with live numbers.
- **3 · Why C wins:** KPI scoreboard, the $0.33M gap, and the 18-month phased plan.

Single static `index.html`, no build step. Figures are simulated from the study (Zendesk list prices, 100,000 contacts a month, $24,000 salary), not forecasts.

## Deployment

Served at [simulator.nexxez.com](https://simulator.nexxez.com/) by a Cloudflare Worker that serves the `public/` folder (see `wrangler.jsonc`) as static assets. Cloudflare builds the repo on each push; the live site updates when changes reach `main`. `_redirects` sends the old `/ethics-decision-lab` and `/chatbot-simulator` addresses to the home page.
