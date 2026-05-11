---
name: free-guide
description: "Research a topic, write a high-quality free resource guide in the user's voice, preview for approval, then publish it as a new page on their own Vercel-hosted guide site — and add it to their /free-resources index. Triggers on /free-guide, 'create a free guide', 'free resource', 'free download', or 'publish educational content'. Runs a one-time setup wizard on first use that scaffolds the user's guide site, captures their brand voice, and connects Vercel + Tavily."
---

# Free Guide Publisher

## What this does

Researches any topic, drafts a free resource guide in the user's voice, shows a preview, then publishes it to their own Vercel-hosted site at `[their-domain]/[slug]`. New guides automatically appear at the top of their `/free-resources` index.

Output goal: from one prompt to a live, branded, high-quality guide URL the user can paste anywhere — in under 5 minutes.

---

## Step 0 — First-Time Setup

**Check for config first.** Look for a file at the skill's own directory:

```
~/.claude/skills/free-guide/config.json
```

(Resolve `~` to the user's actual home directory — `process.env.HOME` or `os.homedir()`.)

**If `config.json` exists:** Load it. Skip the wizard. Go to Step 1.

**If `config.json` does NOT exist:** Run the setup wizard below. Do not skip steps. Do not proceed to Step 1 until setup completes and `config.json` is written.

### Setup wizard

Greet the user:

```
Welcome to /free-guide. Let's get you set up — about 3 minutes, only happens once.

I'm going to:
1. Ask you 6 quick questions about your brand
2. Check that Tavily and Vercel are connected
3. Scaffold a starter guide site on your computer
4. Do your first deploy so you have a real URL
```

**Q1 — Name or brand:** "What's your name or brand? (Appears in the site header and footer.)"

**Q2 — Niche / audience:** "What's your niche? Who are you writing for? (One sentence.)"

**Q3 — Primary CTA URL:** "What's the link readers should click at the end of every guide? (Your community, newsletter, product page, anything.)"

**Q4 — CTA label:** "What should the CTA button say? (e.g., 'Join my community', 'Get the newsletter', 'See the program'.)"

**Q5 — Design:** This is where the user actually shapes how their landing pages look. Do not skip steps. Do not pick for them.

Walk through these design choices one at a time:

**5a. Starting point:** Offer 5 preset directions to anchor the look:
- `dark-rust` — Dark navy bg, warm rust accent, editorial serif
- `dark-sage` — Dark charcoal bg, sage green accent, modern sans
- `dark-electric` — Near-black bg, electric blue accent, geometric sans
- `light-warm` — Cream bg, terracotta accent, classic serif
- `light-mono` — White bg, deep black accent, minimalist sans

**5b. Color customization:** Ask if they want to tweak the colors. Offer:
- Keep the preset palette
- Customize the accent color (paste a hex code, e.g. `#E8945A`)
- Provide a brand URL to pull colors from (skill fetches and suggests a palette)

Confirm final values for: background, card background, accent, accent-bright, text-primary, text-dim.

**5c. Typography:** Ask which font pairing they want. Offer 5 distinctive options (avoid Inter, Roboto, Arial, system defaults):
- `editorial` — Fraunces + JetBrains Mono
- `modern` — Bricolage Grotesque + JetBrains Mono
- `classic` — Playfair Display + IBM Plex Mono
- `bold` — Clash Display + JetBrains Mono
- `clean` — Crimson Pro + IBM Plex Mono

Or accept custom Google Fonts (heading + body + mono).

**5d. Layout choices:** Quick yes/no for each:
- Hero style: large headline only, OR headline + monospace date label above it
- Index card style: minimal text list, OR cards with summary previews
- CTA placement: end of every guide only, OR also in middle of long guides
- Footer: simple text, OR with social links

**5e. Live preview:** Before scaffolding, render a single static `preview.html` showing:
- The homepage / `/free-resources` index with 2 fake example guide cards
- A sample guide page with hero, one body section, and the CTA block

Open it in their default browser with `open` (Mac), `xdg-open` (Linux), or `start` (Windows).

Then ask:
> "How does the design look? Say **yes** to lock it in, or tell me what to change (any color, font, spacing, hero style, anything). I'll regenerate the preview."

Iterate on the preview until they explicitly approve. Do NOT proceed to dependency checks or scaffolding until the design is locked.

**Q6 — Voice samples (optional but recommended):** "Paste 2-3 short writing samples (Instagram captions, blog intros, tweets — anything in your actual voice). I'll use these to match your tone. Or skip and I'll write generically helpful copy."

### Dependency checks

Run these checks. Halt and give exact fix instructions if anything fails.

**Tavily MCP:**
- Try a basic call (any tavily tool with a trivial query)
- If it works: "Tavily connected ✓"
- If it fails: Print exactly:
  ```
  Tavily isn't connected. To fix:
  1. Sign up free at https://tavily.com
  2. Copy your API key from the dashboard
  3. Exit Claude Code (type /exit)
  4. Run: claude mcp add tavily --env TAVILY_API_KEY=your-key-here -- npx -y tavily-mcp
  5. Reopen Claude Code and run /free-guide again
  ```

**Vercel CLI:**
- Run `which vercel` via Bash
- If found: run `vercel whoami` to confirm logged in
- If missing or not logged in:
  ```
  Vercel CLI isn't ready. To fix:
  1. Install: npm install -g vercel
  2. Log in: vercel login
  3. Re-run /free-guide
  ```

**Node:**
- Run `node --version`. Require v18+. If missing, link to https://nodejs.org.

### Scaffold the starter site

Default install path: `~/free-guides-site/`

Ask: "Where should I put your guide site? Press Enter for default (~/free-guides-site) or type a different path."

Create the directory and write these files (templates below in this SKILL.md). Then:

```bash
cd ~/free-guides-site
npm install
```

### First deploy

```bash
cd ~/free-guides-site
vercel --yes
vercel --prod --yes
```

Capture the production URL from the output. Save it to config.

### Write config.json

Save at `~/.claude/skills/free-guide/config.json`:

```json
{
  "name": "User's name or brand",
  "niche": "Their niche",
  "ctaUrl": "https://...",
  "ctaLabel": "Join my community",
  "theme": {
    "preset": "dark-rust",
    "colors": {
      "bgPrimary": "#0B1221",
      "bgDeep": "#070D18",
      "bgCard": "#111B2E",
      "accent": "#C15F3C",
      "accentBright": "#E8945A",
      "textPrimary": "#E8EDF5",
      "textDim": "#8A9BBF",
      "textMuted": "#5A6E8F"
    },
    "fonts": {
      "heading": "Fraunces",
      "body": "Fraunces",
      "mono": "JetBrains Mono"
    },
    "layout": {
      "heroStyle": "headline-with-label",
      "indexStyle": "cards",
      "ctaPlacement": "end-only",
      "footerStyle": "simple"
    }
  },
  "sitePath": "/Users/.../free-guides-site",
  "siteUrl": "https://xxxx.vercel.app",
  "voiceSamples": ["sample 1", "sample 2"],
  "setupComplete": true,
  "setupDate": "YYYY-MM-DD"
}
```

**NEVER save API keys, tokens, or passwords in config.**

Confirm:

```
Setup complete!

Your guide site is live at: [siteUrl]

Now tell me what guide you want to write. Examples:
  /free-guide how to write better cold emails
  /free-guide top 5 prompts for [your niche]
  /free-guide [your topic]
```

Stop here. Wait for the user's next message.

---

## Step 1 — Research

Use Tavily (`tavily_research` or `tavily_search`) to research the topic. Aim for 3-5 quality sources. Focus on:

- Actionable insights, not generic advice
- Real numbers, stats, specific examples
- What the user's niche audience (from `config.niche`) actually struggles with

Skip research if the guide is about a tool the user just built — they have the context already.

---

## Step 2 — Draft the guide

Write in the user's voice. If `voiceSamples` exist in config, mirror their cadence, sentence length, and vocabulary. Otherwise write clearly and directly without filler.

**Structure every guide like this:**

**Title:** Punchy, benefit-driven. Not "A Guide To X". Example pattern: "Stop [common mistake] (Do [better approach] instead)".

**Summary (1-2 sentences):** Hook + promise. For the index card.

**Hero paragraph:** One opening punch that makes the reader want to keep going. Goes under the H1.

**4-7 H2 sections:** Each = one core insight. Build on each other. Typical flow:
- Why the common approach is broken
- Where this better idea comes from (credit sources)
- What the method actually is
- How it works (mechanics)
- How to use it / install it / try it today
- When to skip it

**Resources block:** Card at the bottom with links to sources, related tools, etc.

---

## Step 3 — Preview

Show the full guide as readable markdown in the terminal. Then ask:

> "Does this look good? Say **yes** to build the page and deploy, or tell me what to change."

Do NOT build the page until the user explicitly approves. Revise and re-preview on any change request.

---

## Step 4 — Build the page

Create `${sitePath}/app/[slug]/page.tsx`.

**Slug rules:**
- All lowercase, hyphenated
- Short and descriptive (e.g., `cold-email-tips`, `top-5-prompts`)
- Becomes the URL: `${siteUrl}/[slug]`

Use the page template (below in this SKILL.md). Reference the existing guide pages in `${sitePath}/app/` for structural pattern — match them exactly. Do not invent new CSS or layout.

**Design tokens** are defined in `${sitePath}/app/globals.css` based on the theme picked in setup. Just use the CSS variables:
- `--bg-primary`, `--bg-deep`, `--bg-card`
- `--text-primary`, `--text-dim`, `--text-muted`
- `--accent`, `--accent-light`, `--accent-bright`, `--accent-dim`
- `--border`, `--border-bright`

Every guide ends with the `<CommunityCTA />` component imported from `../components/CommunityCTA`. It auto-reads the CTA from config. Don't re-implement inline.

---

## Step 5 — Add to the guides index

Edit `${sitePath}/lib/guides.json`. Insert the new entry at **index 0** (top of array):

```json
{
  "title": "[The guide title]",
  "summary": "[1-2 sentence summary]",
  "url": "/[slug]",
  "createdTime": "YYYY-MM-DDT00:00:00.000Z"
}
```

Use today's date. Always `T00:00:00.000Z` for date-only parsing.

---

## Step 6 — Build + deploy

```bash
cd ${sitePath}
npm run build
```

Fix any TypeScript / ESLint errors before deploying. Then:

```bash
cd ${sitePath}
vercel --prod --yes
```

The Vercel project alias auto-updates — the new guide is live instantly.

---

## Step 7 — Verify + deliver

```bash
curl -s -o /dev/null -w "%{http_code}" ${siteUrl}/[slug]
curl -s -o /dev/null -w "%{http_code}" ${siteUrl}/free-resources
```

Both should return 200.

Then output:

```
Published!

GUIDE: ${siteUrl}/[slug]
INDEX: ${siteUrl}/free-resources (new entry at top)
```

Copy the guide URL to clipboard with `pbcopy` (Mac) or `xclip -selection clipboard` (Linux) or `clip` (Windows) so the user can paste it into a DM, email, or post.

**Never wrap URLs in `**` (bold markdown)** — that breaks the clickable link in many clients.

---

## Starter site templates

These get written during Step 0 scaffolding. All files relative to `${sitePath}`.

### `package.json`

```json
{
  "name": "free-guides-site",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "15.0.0",
    "react": "19.0.0",
    "react-dom": "19.0.0"
  },
  "devDependencies": {
    "@types/node": "22.0.0",
    "@types/react": "19.0.0",
    "@types/react-dom": "19.0.0",
    "typescript": "5.6.0"
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### `next.config.js`

```js
module.exports = { reactStrictMode: true };
```

### `app/layout.tsx`

```tsx
import "./globals.css";
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Free Guides",
  description: "Free resource guides",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

### `app/globals.css`

Generated from the full `config.theme` object after Step 5 of the setup wizard. Wire every color from `config.theme.colors` into a CSS variable, load the chosen Google Fonts from `config.theme.fonts`, and respect the layout flags from `config.theme.layout` when generating the page templates. The user already approved this design in the preview, so the generated file must match the preview exactly.

Example output for the default `dark-rust` preset:

```css
:root {
  --bg-primary: #0B1221;
  --bg-deep: #070D18;
  --bg-card: #111B2E;
  --text-primary: #E8EDF5;
  --text-dim: #8A9BBF;
  --text-muted: #5A6E8F;
  --accent: #C15F3C;
  --accent-light: #D4785A;
  --accent-bright: #E8945A;
  --accent-dim: rgba(193, 95, 60, 0.12);
  --border: rgba(255,255,255,0.08);
  --border-bright: rgba(193, 95, 60, 0.35);
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { background: var(--bg-primary); color: var(--text-primary); font-family: -apple-system, system-ui, sans-serif; }
```

For other themes, swap the color variables. Same structure.

### `app/page.tsx` (homepage redirects to /free-resources)

```tsx
import { redirect } from "next/navigation";
export default function Home() { redirect("/free-resources"); }
```

### `app/free-resources/page.tsx`

Renders the index. Reads `lib/guides.json` and sorts newest-first. Each guide card links to `/[slug]`. Match the design system from globals.css.

### `app/components/CommunityCTA.tsx`

Reads CTA from a config import. Renders the call-to-action block. Used at the bottom of every guide page.

```tsx
import config from "@/lib/site-config.json";
export default function CommunityCTA() {
  return (
    <section style={{
      background: "var(--bg-card)",
      border: "1px solid var(--border-bright)",
      borderRadius: 16,
      padding: 32,
      textAlign: "center",
      marginTop: 48
    }}>
      <h2 style={{ fontSize: "1.6rem", marginBottom: 12 }}>Want more like this?</h2>
      <p style={{ color: "var(--text-dim)", marginBottom: 20 }}>
        Built by {config.name}. {config.ctaLabel.toLowerCase().includes("join") ? "" : ""}
      </p>
      <a href={config.ctaUrl} style={{
        display: "inline-block",
        background: "var(--accent)",
        color: "#fff",
        padding: "12px 24px",
        borderRadius: 8,
        textDecoration: "none",
        fontWeight: 700
      }}>{config.ctaLabel}</a>
    </section>
  );
}
```

### `lib/site-config.json`

Created during setup from the wizard answers. Schema:

```json
{
  "name": "...",
  "niche": "...",
  "ctaUrl": "...",
  "ctaLabel": "...",
  "theme": "dark-rust"
}
```

### `lib/guides.json`

Starts as an empty array `[]`. Each new guide gets prepended.

### `.gitignore`

```
node_modules
.next
.vercel
.DS_Store
```

---

## Voice notes

Write in the user's voice (from `config.voiceSamples`). If no samples exist, default to:

- Direct, confident, no hedging
- Short sentences. One idea per sentence.
- Talks like a person, not a copywriter
- Calls out common mistakes without being preachy
- Gives genuine hope and a real path forward

Always: no em dashes. No "it's worth noting that". No corporate filler.

---

## Redesign later

If a user runs the skill and says "I want to change the design", "redesign my site", "update my theme", or anything similar:

1. Load existing `config.json`
2. Re-run Step 5 (5a → 5e) only. Skip Q1-Q4 and Q6.
3. Iterate the live preview the same way as first-run.
4. On approval, regenerate `app/globals.css`, fonts, and any layout-driven components in their existing site.
5. Ask if they want to redeploy now or wait until their next guide.

Their existing guides keep working. Only the styling changes.

---

## Rules

1. **Always run Step 0 first.** If `config.json` doesn't exist, do setup. Never skip.
2. **Always preview content before building.** User approves the guide copy, then you build the page.
3. **Always insert at the TOP of `guides.json`** — newest first.
4. **Always test the build locally** with `npm run build` before `vercel --prod`. Catches TypeScript errors early.
5. **Never create new CSS systems.** Use the variables in `globals.css`.
6. **Never wrap URLs in markdown bold** — breaks the link.
7. **Never save secrets to config.json.** Names and URLs only.
8. **Never write em dashes.** Use periods, commas, parentheses, or line breaks.

---

Built by [@tenfoldmarc](https://instagram.com/tenfoldmarc). Follow for daily AI automation builds — real systems, not theory.
