# Free Guide
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

Turn any topic into a published, branded free resource guide on your own website. One command researches the topic, writes the guide in your voice, builds the page, and deploys it live. You get a real URL you can share anywhere in under 5 minutes.

Perfect for creators, coaches, and operators who want to give away high-quality lead magnets without spending hours in a page builder.

---

## What It Does

1. On first run, asks you 6 quick questions about your brand (name, niche, primary CTA, theme) and captures writing samples to learn your voice.
2. Scaffolds a starter Next.js guide site on your computer and deploys it to Vercel so you have your own live URL.
3. From then on: type `/free-guide [topic]` and it researches the topic using Tavily.
4. Drafts a full guide in your voice, structured for skimmability with a punchy title, hero paragraph, and 4-7 sections.
5. Shows you a preview in the terminal. You approve or ask for changes.
6. Builds the Next.js page, adds the guide to the top of your `/free-resources` index, and deploys to production.
7. Drops the live URL on your clipboard so you can paste it into a DM, email, or social post.

---

## Requirements

- A Mac, Linux, or Windows computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- A [Tavily](https://tavily.com) account (free tier works) for research
- A [Vercel](https://vercel.com) account (free tier works) for hosting
- Node.js v18 or newer ([nodejs.org](https://nodejs.org))

Don't worry about connecting these manually — the skill walks you through everything on first run.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Windows:** Press `Win + R`, type **cmd**, hit Enter. (If you have Git Bash, use that instead.)
**Linux:** Open your terminal app.

### Step 2 — Run this command

Copy-paste this entire line and hit Enter:

```bash
git clone https://github.com/tenfoldmarc/free-guide-skill ~/.claude/skills/free-guide
```

You'll see some text scroll by. Wait until it finishes (takes a few seconds).

### Step 3 — Open Claude Code

In the same terminal window, type:

```bash
claude
```

Hit Enter. Claude Code will open.

### Step 4 — Run the skill

Type:

```
/free-guide
```

Hit Enter. On your first run, the skill will walk you through the 3-minute setup wizard. After that you can just type `/free-guide [your topic]` anytime.

---

## Usage

**First run:**
```
/free-guide
```
Setup wizard → scaffolds your site → first deploy → live URL.

**Every run after:**
```
/free-guide top 5 prompts for fitness coaches
```
Researches → drafts → previews → on your approval, deploys to your site.

```
/free-guide why most cold emails fail
```
Same flow. Different topic. Same site, same voice, new page at the top of your free resources index.

---

## Updating

To get the latest version:

```bash
cd ~/.claude/skills/free-guide && git pull
```

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
