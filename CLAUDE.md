# Lexaura — Website Project

This workspace is for building the **lexaura.ca** marketing website. Claude acts as designer and developer. The site sells AI-powered voice calling services to real estate agents in Vancouver (and eventually broader Canada).

---

## Who We Are

**Company:** Lexaura
**Founder:** Danish Babar (danishbabar@lexaura.ca)
**Model:** B2B Voice AI Agency — we sell AI receptionist services to real estate agents
**Core product:** An AI receptionist named **Sarah** that answers calls 24/7 in the agent's name, qualifies leads, and texts the agent a summary. Powered by Vapi.ai.

---

## The Offer

**Price:** $297/month per agent
**Setup:** Live in 48 hours
**Core pain we solve:** Real estate agents miss 3–5 inbound calls a week after 6pm. Buyers and sellers who don't leave voicemails just call the next agent. Sarah answers every call, qualifies the lead, and the agent never misses another opportunity.

**Key selling points:**
- Answers every call 24/7 — evenings, weekends, during showings
- Speaks in the agent's name (e.g. "Thank you for calling Adam Chahl Real Estate")
- Qualifies the lead live on the call
- Texts the agent a summary immediately after
- $297/month, no long-term contract, live in 48 hours

---

## Sarah — The AI Receptionist

| Field | Value |
|---|---|
| Assistant ID | `a34019df-12ed-4eb2-ba42-1d9ad5e600aa` |
| Name | Sarah |
| Voice | ElevenLabs Bella |
| Model | GPT-4o |
| Platform | Vapi.ai |
| Public key (web SDK) | `d8c92787-1fdd-458e-b223-7e4bcf2e37e5` |

The live demo site is at **https://lexaura-outreach-n8n.vercel.app/** — it lets visitors click a button and have Sarah call them in real time via the Vapi web SDK.

---

## Target Customer

**Primary:** Real estate agents in Vancouver, BC
**Secondary:** Agents across Canada (future)
**Profile:** Solo agents or small teams (1–5 people), active on Google, high rating (4.5+), likely using an iPhone, working long hours, losing leads to competitors who pick up faster

**Pain signals we use in outreach:**
- Missing after-hours calls
- Competing against tech-forward agents
- Every missed call = a lost commission ($15K–$30K per deal)

---

## Brand

**Name:** Lexaura
**Tone:** Professional but direct. No fluff. Speaks to lost revenue, not to "AI innovation."
**Colour palette (suggested):** Navy (#0C2340) as primary, white, clean accent (gold or light blue TBD — your call)
**Domain:** lexaura.ca (on Netlify)

---

## Hosting & Deployment

| Resource | Detail |
|---|---|
| Main site | lexaura.ca — hosted on **Netlify** |
| Demo site | lexaura-outreach-n8n.vercel.app — hosted on **Vercel** (separate repo) |
| DNS | lexaura.ca → Netlify; demo.lexaura.ca CNAME → cname.vercel-dns.com |

**Deploy process for lexaura.ca:**
- Push to GitHub → Netlify auto-deploys (standard Netlify + GitHub integration)
- No manual deploy steps needed for the main site

---

## What Already Exists

### Demo Site (separate, already live)
- Built with Vite + @vapi-ai/web SDK
- Source: `/demo/` folder in the outreach repo
- Deployed at Vercel: `prj_GWUMxkqCh4yTF1r12s2k6oBDaezL`
- The demo lets visitors talk to Sarah live — this is our main conversion tool

### Outreach Automation (separate repo, already running)
- 6 n8n workflows on a self-hosted Google Cloud instance
- Finds real estate agents → researches them → generates personalised demo URLs → emails them → detects replies
- 163 leads in the pipeline currently

---

## What the Website Needs to Do

1. **Explain the product clearly** — what Sarah does, why agents need it, how it works
2. **Drive to the demo** — the primary CTA is "Hear Sarah take a call" → links to the live Vapi demo
3. **Handle objections** — price ($297/mo), setup time (48 hrs), trust (real estate specific)
4. **Look credible** — not a generic SaaS landing page; built for real estate agents specifically
5. **Contact / book a call** — secondary CTA for agents who want to talk to Danish

## Pages (suggested minimum)

- `/` — Hero, product explanation, demo CTA, pricing, FAQ, footer
- `/demo` — Dedicated demo page (or redirect to Vercel demo)
- `/contact` — Simple contact form or Calendly embed

A single-page site is fine for launch. Keep it fast and clean.

---

## Tech Stack for This Repo

Use whatever makes sense for a fast, clean static/SSR marketing site. Suggestions:
- **Next.js** (if you want SSR/SEO) or **Astro** (if pure static is fine)
- Tailwind CSS for styling
- Deploy via Netlify (already set up for lexaura.ca)

---

## Key Links & Resources

| Resource | URL / ID |
|---|---|
| Live demo | https://lexaura-outreach-n8n.vercel.app/ |
| Vapi public key | `d8c92787-1fdd-458e-b223-7e4bcf2e37e5` |
| Vapi assistant ID | `a34019df-12ed-4eb2-ba42-1d9ad5e600aa` |
| Danish's email | danishbabar@lexaura.ca |
| Notification email | danishbabar0207@gmail.com |

---

## Context from Outreach Work

The cold email copy that gets the best engagement leads with:
> "Most real estate agents in Vancouver miss 3–5 inbound calls a week after 6pm — buyers and sellers who don't leave voicemails. They just call the next agent who picks up."

This framing (lost commission, not AI technology) is what resonates. The website should follow the same logic — lead with the pain, not the feature.

The demo is our strongest asset. Every page should funnel toward it.
