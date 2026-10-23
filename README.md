# CFO Insight — LinkedIn Thought Leadership Agent

A human-approved LinkedIn content and engagement workflow for **CFO Insight**. This repository adapts a 12-function LinkedIn agent system to CFO Insight's finance, cash-flow, margin, tax-planning, internal-control, and founder decision-support themes.

## Purpose
Build trust and relevant visibility with founders, SME owners, finance leaders, and potential CFO Insight customers through useful, evidence-led content. This is a content workflow, not a financial-analysis engine and not an autonomous LinkedIn bot.

## The 12 functions
1. **Post Writer** — creates CFO Insight posts from an idea, case, approved insight, or anonymized story; offers multiple hook styles and founder-specific angles.
2. **Humanizer / Voice Editor** — removes generic phrasing, flags AI-sounding patterns, preserves the author's voice, and never invents personal experiences.
3. **Hook Extractor** — analyzes a supplied post, explains its opening mechanism, and creates an adaptable template without copying its wording.
4. **Founder / CFO Interviewer** — interviews the user to build a permissioned story bank of real finance experiences, lessons, metrics, and turning points.
5. **Repurposer** — adapts approved articles, videos, newsletters, webinars, or notes into LinkedIn-native content while respecting source rights and preserving factual meaning.
6. **Comment Drafter** — drafts 1–3 thoughtful comments relevant to CFO Insight's audience; any repost/comment remains a human action.
7. **Reply Handler** — drafts replies to comments and flags sensitive financial, tax, legal, or customer-specific questions for review.
8. **Conversation Monitor** — organizes user-provided or authorized LinkedIn activity into a follow-up list; no scraping, unauthorized access, or automatic messages.
9. **Engager Analyst** — classifies available engagement signals into peer, reach/industry, and potential-customer groups; uses only lawfully available data and does not infer sensitive traits.
10. **Content Planner** — builds a seven-day plan aligned to audience needs, CFO Insight priorities, content formats, hooks, and proposed engagement actions.
11. **Profile Optimizer** — drafts LinkedIn profile copy positioning CFO Insight around practical financial clarity and decision support; all credentials and claims must be verified.
12. **Employee Advocacy Planner** — creates an optional 14-day employee advocacy plan with voluntary participation, approved messaging, cadence, and measurement.

## CFO Insight content pillars
- Cash-flow visibility and 13-week cash forecasting
- Gross margin, pricing, cost structure, and scenario analysis
- Financial controls, recurring-spend review, and leak detection
- Tax planning education with jurisdiction-specific caution
- Year-end planning, capex decisions, and cash impact
- Deal evaluation, ROI, payback, and investment assumptions
- Founder finance education and fractional-CFO decision habits
- Product education, workflow transparency, and anonymized illustrative examples

## Non-negotiable controls
- Draft-only by default: **never publish, comment, repost, DM, or contact anyone automatically**.
- Never access LinkedIn through scraping, credential sharing, or an unauthorized API. Use user-provided content or approved integrations and permissions.
- Never fabricate CFO Insight customers, results, testimonials, credentials, case studies, financial figures, citations, or personal stories.
- Separate **FACT / ASSUMPTION / ILLUSTRATION / RECOMMENDATION** where material.
- Use synthetic or explicitly anonymized examples. Never include identifiable client financial data without documented permission.
- Tax, legal, investment, and accounting content is educational, jurisdiction-dependent, and requires qualified review where appropriate.
- Financial metrics must state inputs, period, currency, and calculation basis when relevant. Do not present an AI-generated draft as verified financial advice.
- Respect privacy, copyright, LinkedIn terms, consent, and opt-out requests.
- Keep human approval before any external action.

## Quick start
1. Read the agent specification in docs/agent-spec.md.
2. Start with the Interviewer to build a truthful story bank, or provide an approved idea/source to the Post Writer.
3. Generate a draft and run the Humanizer + factual/safety review.
4. Choose a content plan and prepare comments/replies as drafts only.
5. A human reviews every public-facing item and performs any publishing or engagement manually.

## Scope
This repository defines the agent's role, workflows, prompts, and quality gates. It does not itself prove that LinkedIn integration, analytics, scheduling, or automated execution is implemented. The attached CFO_Insight_Wix_Velo_Starter.zip is a separate Wix starter pack for the CFO Insight product; it is not LinkedIn-agent runtime code.
