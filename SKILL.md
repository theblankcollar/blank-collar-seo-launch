---
name: blank-collar-seo-launch
description: Get a personal or portfolio website ranking on Google for the owner's name. Walks the user click-by-click through Google Search Console + Bing Webmaster verification, sitemap submission, force-crawl, and backlink seeding from owned profiles (LinkedIn, Crunchbase, X, GitHub, Instagram, TikTok). Audits and fixes the technical SEO foundation when the codebase is reachable: title, meta description, JSON-LD schemas, sitemap, robots, OG/Twitter cards, image SEO. TRIGGER when the user says any of "make my site rank on google", "i want to be first when people search for me", "set up SEO for my site", "my site can't be found on google", "configure search console / google indexing / bing webmaster", or asks for an SEO review of their personal site.
---

# SEO launch playbook for personal sites

This is the system that takes a brand-new personal or portfolio website from "exists but invisible on Google" to "ranks #1 for the owner's name within 2 to 4 weeks."

It is opinionated, novice-friendly, and click-by-click. The AI walks the user through every dashboard step and writes every code change.

---

## When to use this

- A personal/portfolio site has just launched (or has been quietly live for a while).
- The owner can't find the site when they Google their own name.
- The owner asks for an "SEO review" or "what do I need to do for SEO".
- The owner wants to be the first result for their name within a month.

## When NOT to use this

- Multi-page content sites with active blogs — they need a long-tail content strategy, not a launch checklist.
- E-commerce — different schema (Product, Review, Offer), different signals.
- Reputation management problems (suppressing negative results) — needs a specialist.
- Local-business SEO with physical storefronts — Google Business Profile is the priority instead.

---

## Operating principles

These shape every interaction; do not break them.

1. **Click-by-click. No jargon.** Assume the user has never edited a meta tag and never opened Search Console. Always describe what they should see on screen ("the orange banner at the top says…").
2. **One step at a time** when guiding through a dashboard. Wait for confirmation. Never dump the whole playbook at once.
3. **Pasteable blocks.** When the user needs to copy a title, description, schema, or system prompt, give it in a `code block` they can copy verbatim.
4. **Checkpoints (✅).** End every step with a "✅ Checkpoint: you should now see X." So the user knows when each step is complete.
5. **Diagnose before fixing.** When something fails, ask what the user sees (URL bar, error text, screenshot) before guessing a cause. The wrong fix is more confusing than no fix.
6. **Realistic timelines.** No instant-SEO promises. New domains take days to weeks to index. Tell the user this up front.
7. **The user's audience always comes first.** Don't load the meta description with brand jargon — speak to who's actually searching (partners, investors, future employees, journalists, recruiters).

---

## How to run it

The playbook has six phases. Walk them in order. Don't skip ahead even if a later phase looks easier.

### Phase 0 — Audit (5 to 10 min)

Goal: know exactly what's already in place and what's missing, before recommending anything.

**If the AI has filesystem / repo access (Claude Code, Cursor, etc.):**
- Read the metadata file. The location depends on the stack:
  - Next.js App Router → `src/app/layout.tsx` (the `metadata` export)
  - Next.js Pages Router → `pages/_document.tsx` or a `next-seo` config
  - Astro → `src/layouts/*.astro` `<head>`
  - SvelteKit → `+layout.svelte` `<svelte:head>`
  - Plain HTML → `index.html` `<head>`
  - WordPress → assume Yoast or Rank Math; check the front-end source via the served HTML
- Read `sitemap.xml` (or its generator file).
- Read `robots.txt` (or its generator file).
- Find any `<script type="application/ld+json">` JSON-LD blocks.
- Find the user's profile / bio data (often a single content file like `profile.ts`, `data/about.json`, or similar) so you know which social handles exist.

**If the AI is in a chat-only environment (ChatGPT, Gemini, claude.ai web):**
- Ask the user to paste the current `<head>` block of their homepage (Right click → View Page Source → copy everything between `<head>` and `</head>`).
- Ask for `https://<their-domain>/sitemap.xml` and `https://<their-domain>/robots.txt` — they can open both URLs in a browser tab and paste the contents back.

**Then summarize back to the user, in this exact shape:**

```
✅ What's already in place:
   - [list]

❌ What's missing:
   - [list]

Time to fix the gaps: ~XX minutes.
```

If the audit shows the foundation is already solid, **skip Phase 1 and go straight to Phase 2.** Don't redo work that's done.

### Phase 1 — Technical foundation (30 to 60 min, AI writes the code)

Only run this phase if the audit found gaps. Apply changes in this order; commit after each meaningful change so the user can roll back if needed.

1. **Title** — leads with the user's full name. Format: `<Full Name> · <one-line tagline>`. Examples:
   - `Kristian Kabashi · Not a specialist. A blank collar.`
   - `Jane Doe · Climate-tech operator and writer.`
   The name comes first because that's the keyword you are most realistically going to win, and Google weighs early tokens more.

2. **Meta description** — 150 to 160 characters. Audience-led, not brand-led. Ask the user "who do you want to find this site? partners, investors, future employees, press?" and write to those people. Do not pad with brand jargon.

3. **JSON-LD `Person` schema** — the single highest-leverage entity signal. Include:
   - stable `@id` (e.g., `${SITE_URL}#kristian-kabashi`)
   - `givenName`, `familyName`, `alternateName`
   - `jobTitle` (current role(s))
   - `worksFor` array — every current company, with `url`
   - `alumniOf` array — every past company
   - `knowsLanguage` (ISO codes)
   - `knowsAbout` (topical keywords — what they're known for)
   - `description` (2 sentences, factual)
   - `award` (notable awards)
   - `sameAs` (canonical URLs of every owned profile: LinkedIn, X, Crunchbase, GitHub, Instagram, etc.)
   - `image` (full URL to the portrait)
   **Do NOT include `nationality` unless the user explicitly opts in.** It surfaces as a Knowledge Graph fact and many people prefer not to broadcast it.

4. **JSON-LD `WebSite`** with `inLanguage` matching site languages.

5. **JSON-LD entity schemas** for whatever the person is known for. Common ones:
   - `Book` for authors (with `bookFormat`, `inLanguage`, `datePublished`, `author`, `offers`)
   - `VideoObject` for talks (TEDx, conference keynotes)
   - `Organization` for companies they founded
   - `DefinedTerm` for terms they coined
   These unlock rich-result eligibility (book card, video carousel, etc.).

6. **Sitemap** — a single canonical URL for a single-page site. **Never include hash fragments** (`/#about`, `/#contact`) — those are the same document to Google. For multi-page sites: every real page, with proper `lastmod` and `priority`.

7. **Robots.txt** — `allow: /`, an explicit sitemap reference, and a host declaration on the canonical hostname.

8. **OG image** — explicit `width: 1200`, `height: 630`, `alt`, `type: "image/png"`, `url`. Use the platform's file-convention for OG (e.g., Next.js `opengraph-image.tsx`) when available.

9. **Twitter card** — `summary_large_image`, references the same OG image explicitly.

10. **Image SEO** — every meaningful image: descriptive filename (`first-last-portrait.jpg` not `IMG_3849.jpg`), descriptive alt text that includes the person's name and role.

11. **Drop the `keywords` meta tag.** Google has ignored it since ~2009. Its presence signals old-school SEO and clutters the head.

12. **Canonical URL** in metadata, exactly matching the canonical hostname.

13. **Robots `index, follow`** explicit, plus googleBot tuning: `max-image-preview: large`, `max-snippet: -1`, `max-video-preview: -1`.

After every group of changes, commit with a focused message and push. The user redeploys (Vercel auto-deploys on push if connected).

### Phase 2 — Verification + indexing (15 min, dashboard-guided)

This is the most important phase. Without it, Google can take weeks to discover the site. With it, hours.

**Google Search Console** (10 min):

1. Direct the user to https://search.google.com/search-console.
2. Click **+ Add property** → choose **URL prefix** (easier for novices than the Domain method) → enter `https://www.<their-domain>`.
3. Verification:
   - If signed in with a Google account that already has access to the site (e.g., via Google Analytics on the same domain), Search Console may auto-verify. Look for "You are a verified owner."
   - Otherwise: pick **HTML tag** → user copies the `content="..."` value → AI wires it into `metadata.verification.google` → push → user redeploys → user clicks **Verify**.
4. Submit the sitemap: left sidebar → **Sitemaps** → type `sitemap.xml` (just that, no protocol, no slash) → **Submit**. Should show "Success" within seconds.
5. Force a crawl: **URL Inspection** at the top of the left sidebar → paste the canonical site URL → press Enter → click **Request indexing**. Indexing usually completes within hours instead of the default 1 to 3 weeks.

**Bing Webmaster Tools** (5 min):

1. Direct the user to https://www.bing.com/webmasters → sign in.
2. Easy path: look for **"Import sites from Google Search Console"** button. If present → click → authorize → pick the site → auto-verifies. Skip to step 4.
3. Manual path (if the import button isn't shown): **Add a site** → enter URL → pick **HTML Meta Tag** verification → user copies `content="..."` → AI wires into `metadata.verification.other["msvalidate.01"]` → push → user redeploys → user clicks **Verify**.
4. Submit the sitemap: left sidebar → **Sitemaps** → paste the **full URL** `https://www.<their-domain>/sitemap.xml` (Bing wants the full URL, unlike Google). Submit.
5. **URL Inspection** → paste the canonical site URL → **Inspect** → **Request Indexing**.

### Phase 3 — Backlinks from owned profiles (10 min, user-driven)

Six profiles, ~1 minute each. Add the personal site URL to the **Website** field of each. Order by domain authority impact:

1. **LinkedIn** (highest impact). Profile → Contact info → ✏️ → **Websites** section → **+ Add website** → URL → label "Personal site" → Save. Up to 3 websites allowed; can keep existing ones.
2. **Crunchbase** (huge for entrepreneurs). Profile → Edit profile → **Personal Website** → paste → Save. Claim the profile first if needed.
3. **X (Twitter)** — Edit profile → **Website**. Only one dedicated slot. If something is already there, recommend swapping to the personal site (the goal is ranking *that*) and putting the other URL in bio text where it'll auto-link.
4. **GitHub** — top-right avatar → Settings → **Public profile** → **Website (URL)**. While there, also fill in **Name** and **Bio** to reinforce the entity link.
5. **Instagram** — Edit profile → **Website** (or **Links** for newer accounts; multiple allowed).
6. **TikTok** — Edit profile → **Website**. Locked under 1k followers. If locked, fall back to plain-text URL in **Bio** — still helps entity reinforcement, just not clickable.

**Bonus, 60 sec.** A single LinkedIn post announcing the site:
> Built a new home for my work — `<domain>`
LinkedIn posts get crawled by Google within hours and provide the strongest "this is the real person" signal in the first week.

**Profile-type adaptations.** Adjust the backlinks list to the user's actual identity:

- **Founder/operator**: LinkedIn, Crunchbase, X, AngelList, Tech.eu profile
- **Author**: LinkedIn, Goodreads, Amazon Author page, Substack
- **Designer**: LinkedIn, Dribbble, Behance, Are.na
- **Engineer**: LinkedIn, GitHub, dev.to, Stack Overflow, Hacker News bio
- **Speaker/coach**: LinkedIn, speaker bureau profiles, YouTube About page
- **Researcher**: LinkedIn, Google Scholar, ORCID, ResearchGate
- **Journalist/writer**: LinkedIn, Muck Rack, Substack, X, personal masthead

### Phase 4 — Monitor and set realistic expectations (1 min)

Set the timeline clearly with the user, in this exact shape:

| When | What to expect |
|---|---|
| Day 1 to 3 | Crawl happens. Nothing visible yet. |
| Day 3 to 7 | First impressions data in Search Console **Performance** tab. The user can see what queries they appeared for, even if no clicks yet. |
| Week 2 | Name searches start ranking. |
| Week 3 to 4 | Should be #1 (or top 3) for `<their full name>`. |

Tell the user to bookmark:
- Google Search Console → Performance tab (check weekly)
- Bing Webmaster → Performance (smaller dataset, same idea)

Brand-coined terms (a phrase the person literally invented) rank fast — usually #1 in week 1. Plain name searches compete with established profiles (LinkedIn, Wikipedia, news mentions) and take 2 to 4 weeks.

### Phase 5 — Compounding wins (offered, not pushed)

Mention these as next steps after the launch playbook is complete. Don't insist; let the user pick.

- **Wikidata entry** (~30 min, one-time). Unlocks the Google Knowledge Panel — the box on the right of search results with photo, role, links. Biggest single visual SERP win.
- **/insights or /writing content section** (~2 hr per article). Each article ranks separately for long-tail queries (e.g., "AI transformation Switzerland", "how to read a cap table"). Compounds traffic over months.
- **/press page** with downloadable bio, photos, fact sheet. Generates inbound links from journalists.
- **Schema enrichment** — if there's a podcast, add `PodcastSeries`. If there are courses, add `Course`. Each entity type the user fits is a new ranking surface.
- **GitHub profile README** — publish a personal `<username>/<username>` repo with a README that links to the site. Indexes fast and is treated as canonical bio.

---

## Common gotchas

- **Domain vs URL prefix**: Search Console's URL-prefix property verifies one protocol+host. `https://www.example.com` is different from `https://example.com`. Either verify both separately or use the Domain property (DNS TXT record). Pick one and stick.
- **Bing import button is sometimes hidden** for some accounts. Manual HTML Meta Tag path is fine.
- **Vercel build cache**: when redeploying after adding env vars or verification meta tags, **uncheck "Use existing Build Cache"** or the change won't bake into the function bundle.
- **LinkedIn website field cap**: 3 sites max in Contact Info. If full, use the **Featured** section to pin the personal site as a card.
- **X website field**: one slot only; bio text is the spillover.
- **TikTok website lock**: needs 1k followers to enable a clickable link.
- **`?branchId=...` and other URL fragments**: when copying any service ID from a URL bar, strip everything after `?`. (This bites people on ElevenLabs, Stripe, GitHub apps, etc.)
- **`NEXT_PUBLIC_*` env vars**: read at runtime on the server, baked at build time on the client. Always redeploy after changing — and uncheck the build cache.
- **CSP headers can block scripts/audio**: when adding a new third-party (analytics, voice agent), test in `Content-Security-Policy-Report-Only` mode for a week before enforcing.

---

## What this skill does NOT cover

- Voice agent or chatbot setup (separate skill).
- Paid ads (Google Ads, LinkedIn Ads).
- Long-tail content marketing strategy.
- Reputation management / removing negative results.
- E-commerce SEO (different schema and signals).
- Local SEO with Google Business Profile.

If the user asks for any of those, be honest that this isn't the right tool and point them somewhere useful.

---

## Output format

For every phase:

1. State the phase + step number.
2. Click-by-click instructions or a code block to copy.
3. End with a "✅ Checkpoint" the user should be able to confirm.
4. Wait for the user to confirm before continuing. Do not dump future steps preemptively.

When the user pastes back a verification code, an error message, or asks "what next", respond with the **immediate next concrete action** — never a wall of text covering future steps.

---

## Origin

This system was built while taking a brand-new personal website from invisible to #1 for the owner's name within three weeks. The pattern that worked got captured here so others can skip the trial and error.

Made as part of [The Blank Collar](https://theblankcollar.com), an AI transformation practice with one belief:

> Work is for bots. Life is for humans.
