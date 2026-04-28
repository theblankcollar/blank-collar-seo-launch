# Blank Collar SEO Launch

> Get a personal website ranking on Google for the owner's name. From invisible to top of search in 2 to 4 weeks.

Built for founders, operators, authors, designers, and anyone who just launched a personal site and can't find it when they Google their own name.

This is the system that worked. Now it's in here so you can run it on every site you ever build.

---

## What this is

An SEO playbook in skill form. You drop it into your AI assistant of choice, point it at your website (or just your domain), and the AI walks you through everything — click by click, dashboard by dashboard, until your site is verified, indexed, backlinked, and on its way to ranking.

Works with Claude, ChatGPT, Gemini, Cursor, and any modern AI assistant that follows detailed instructions. The format is plain markdown with a YAML header.

No SEO agency. No paid tools. No "instant ranking" lies.

Instead, you get:

- **An audit first.** The AI reads your current metadata (or asks you to paste it) and tells you exactly what's already in place and what's missing. No guessing.
- **The technical foundation, written for you.** Title that leads with your name. Audience-led description. JSON-LD `Person` schema with stable @id, knowsLanguage, knowsAbout, sameAs, the works. `Book`, `VideoObject`, `Organization` schemas where they fit. Clean sitemap. Image SEO with descriptive filenames and alt text.
- **Search Console verification, narrated.** The AI walks you through Google Search Console and Bing Webmaster Tools, button by button. When you need to paste a verification code, you paste it back into the chat — the AI wires it into your code, you redeploy, you click Verify. Done.
- **Forced indexing.** Instead of waiting weeks for Google to discover your site, you submit the sitemap and click "Request indexing" on day one. Crawl happens within hours.
- **The backlinks list that actually matters.** LinkedIn, Crunchbase, X, GitHub, Instagram, TikTok. Six profiles, one minute each. The AI tells you exactly where the Website field hides on every platform (it's different on each).
- **Realistic expectations.** Day 1 to 3: crawl. Day 3 to 7: first impressions data. Week 2 to 4: you should be ranking. The AI sets the timeline so you stop refreshing Google every hour.

---

## Who this is for

- **Founders and operators** who built a personal site and want it to be the first thing partners, investors, and recruiters find.
- **Authors and creators** who need their name to outrank their book's Amazon page (because owning your namespace is leverage).
- **Designers, engineers, researchers** with a portfolio that exists but doesn't show up.
- **Consultants and coaches** whose ideal lead types their name into Google before booking a call.
- **Anyone with a brand-new domain** who's never set up Search Console and doesn't want to read a 3000-word guide to figure it out.

---

## What you get when you run it

Real example. User says: *"I just launched kristiankabashi.com and Google can't find it. Help."*

The AI responds with:

```
Phase 0 — Audit (5 min)

Reading your metadata file…

✅ What's already in place:
   - Title leads with your name
   - JSON-LD Person + WebSite schemas
   - Sitemap at /sitemap.xml
   - Robots.txt allows everything
   - OG image with explicit dimensions

❌ What's missing:
   - Google Search Console not verified
   - Bing Webmaster not verified
   - No backlinks from your owned profiles

Time to fix the gaps: ~25 min total.

Ready to start? I'll walk you through Google Search Console first.
```

You say "yes". The AI walks you to https://search.google.com/search-console, tells you exactly what to click, what to paste back, and waits for you to confirm each step.

When you hit a verification code, you paste it. The AI updates your code, pushes, you redeploy in Vercel, you click Verify. Green check. Move to the next phase.

By the end of one session, you've done in 25 minutes what most people stretch over weeks (or never finish).

---

## Two modes: codebase or chat-only

The skill adapts to where you're using it.

**With codebase access (Claude Code, Cursor, Aider).** The AI reads your repo directly: metadata file, sitemap, robots, JSON-LD, profile data. Audit is automatic. Code changes get committed and pushed by the AI. You only touch dashboards.

**Chat-only (ChatGPT, Gemini, claude.ai web).** The AI asks you to paste your current `<head>` block (right-click → View Page Source on your homepage). Then it tells you exactly what to change and where. You apply the edits in your repo (or your no-code platform) and confirm.

Either way, the playbook is the same. The mechanics adapt to your tools.

---

## How to use it

The skill is a single `SKILL.md` file. Pick your platform.

### Claude (claude.ai, Claude Desktop, Claude Code)

For **Claude Code** or any Claude environment that supports skills:

```bash
git clone https://github.com/theblankcollar/blank-collar-seo-launch.git ~/.claude/skills/blank-collar-seo-launch
```

For **Claude Desktop with Projects**: open a Project, paste the contents of `SKILL.md` into the Project's custom instructions.

For **claude.ai web**: paste the contents of `SKILL.md` at the start of a fresh chat.

### ChatGPT

**As a Custom GPT (recommended):** create a new GPT, paste the contents of `SKILL.md` into the Instructions field, save. Now any conversation with that GPT runs the SEO playbook.

**As a one-off in any chat:** paste `SKILL.md` at the start of a fresh chat with this opener:

> The following is an SEO playbook I want you to follow for the rest of this conversation. After you read it, I'll tell you about my website.

Then paste `SKILL.md`, then describe your site (or paste its URL).

### Gemini

**As a Gem (recommended):** create a Gem in Gemini, paste `SKILL.md` into the instructions, save.

**As a one-off:** paste `SKILL.md` at the start of a fresh chat with the same opener as above.

### Cursor or other AI coding assistants

Paste `SKILL.md` into your custom rules, system prompt, or `AGENTS.md` file (depending on what your assistant supports).

### Any other AI assistant

If your AI of choice can read and follow detailed text instructions, it can run this playbook. Paste `SKILL.md` at the start of a conversation with the opener above. Most modern assistants will respect it.

---

## What you actually need ready before you start

Before running the skill, gather (or have access to):

- The site's repo (or admin access to the no-code platform that hosts it).
- Login to **Google** (the account you want associated with the site's analytics).
- Login to **Microsoft / Bing** (any account; Google sign-in works on Bing Webmaster too).
- Login to your **LinkedIn, Crunchbase, X, GitHub, Instagram, TikTok** profiles. Whichever ones you have. The AI adapts to whatever exists.
- Login to your **deploy platform** (Vercel, Netlify, etc.) to redeploy after metadata changes.

You don't need any paid SEO tools. Search Console and Bing Webmaster are free.

---

## Installation paths summary

| Where you use AI | What to do |
|---|---|
| Claude Code | Clone into `~/.claude/skills/blank-collar-seo-launch` |
| Claude Desktop with Projects | Paste `SKILL.md` content into a Project's instructions |
| claude.ai web | Paste `SKILL.md` at the start of a fresh chat |
| ChatGPT Custom GPT | Paste `SKILL.md` into the GPT's Instructions |
| ChatGPT one-off | Paste `SKILL.md` at the start of a fresh chat |
| Gemini Gem | Paste `SKILL.md` into the Gem's instructions |
| Gemini one-off | Paste `SKILL.md` at the start of a fresh chat |
| Cursor / VS Code AI | Paste into custom rules or system prompt |
| Any other AI assistant | Paste `SKILL.md` at the start of a fresh chat |

---

## What this skill does NOT cover

- Paid ads (Google Ads, LinkedIn Ads, etc.).
- Long-tail content marketing strategy (blog post planning, internal linking, topic clusters).
- Reputation management or removing negative results.
- E-commerce SEO (product schema, reviews, etc.).
- Local SEO with Google Business Profile.

If you need any of those, this isn't the right tool. Use it for the launch playbook and the foundation; pick a different tool for the specialist work.

---

## Customizing it

The skill is yours once you install it. Common edits people make:

- **Tighten the gotchas** to match your stack (e.g., add Vercel-specific notes, or strip them out if you're on Netlify).
- **Pre-load profile-type defaults** if you only ever use this for, say, founders (skip the "what kind of person are you" branching).
- **Translate `SKILL.md`** into your working language. The AI will continue to follow the structure regardless.
- **Add adaptations for new platforms** (Webflow, Framer, Squarespace SEO panels) as you encounter them.

Edit `SKILL.md` directly. Your changes take effect on the next session.

---

## Origin

This system came out of taking a brand-new personal website from invisible on Google to ranking #1 for the owner's name within three weeks, with no paid tools and no agency. The pattern that worked got captured here so other founders can skip the trial and error.

Made as part of [The Blank Collar](https://theblankcollar.com), an AI transformation practice with one belief:

> Work is for bots. Life is for humans.

---

## License

Custom license: free to use with attribution.

You can use, modify, and redistribute this skill for personal or commercial purposes. The only requirement: keep the credit visible.

When you share, fork, embed, or build on this skill, include this line somewhere reasonable (a footer, a credits section, an "About" page, the README of your fork):

> Based on Blank Collar SEO Launch by Kristian Kabashi. https://github.com/theblankcollar/blank-collar-seo-launch

That's it. No payment, no permission requests, no other strings. Just the credit.

See `LICENSE` for the full text.

---

## Contributing

Found a step that's gone stale (Google moved a button, Bing renamed a panel)? A profile platform whose Website field is hiding somewhere new? An adaptation for a stack the skill doesn't yet cover? A gotcha that bit you that should be in the list? Open an issue or a pull request.

Especially welcome:
- Updated dashboard navigation when Google or Bing reshuffle their UIs
- Adaptations for new no-code platforms (Webflow, Framer, Squarespace, etc.) and their SEO panels
- New profile-type checklists (e.g., for academics, podcasters, creators on platforms not yet listed)
- Translations of `SKILL.md` into other languages
- Confirmation reports of which AI assistants this works well with

---

## Credits

Made by [Kristian Kabashi](https://www.linkedin.com/in/kristiankabashi).
Inspired by everyone who launched a site and watched it sit there.
