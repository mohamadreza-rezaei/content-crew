<div align="center">

# 🎬 Content Crew

**One item in. Fact-checked posts, carousels and stories for every brand out.**

An agent skill that runs a whole content team: research, writer, humanizer, designer, video editor and a publisher that waits for per-post approval, or uses standing permission the owner granted for named platforms.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-blueviolet)](skills/multi-brand-content-pipeline/SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-orange)](.claude-plugin/plugin.json)
![Cursor](https://img.shields.io/badge/Cursor-compatible-black)
![Codex](https://img.shields.io/badge/Codex-compatible-lightgrey)

</div>

---

## Why

Posting the same tool or idea for a personal page, an agency and a studio usually means three rushed, near-identical posts, or invented claims. Content Crew splits it into **~70% shared idea, ~30% brand-specific execution**, and keeps every claim traceable to a source.

- 🔁 **No duplicates.** Checks a dedupe log *and* your live feed before picking an item.
- 🔎 **Facts first.** Every brand gets a numbered `facts.txt` with sources. Writers can't use anything else.
- 🗣️ **Real brand voices.** "I" for the founder, "we" for each company, or `NO CONTENT` when there is no honest angle.
- ✍️ **Experience-first copy.** Posts and captions lead with installed, used-for-a-while experience, then the tool. They read as practitioner notes, not a product pitch. No invented anecdotes or results; a docs-only case is framed openly as a first look.
- 🧩 **Four LinkedIn templates.** `experience` (8–15 lines), `tool_intro` (6–12), `news` (5–10), `how_to` (7–15). Line 1 is a short domain label in the post's language, so a personal page can cover frontend, backend, DevOps or AI as one recognisable series.
- 🪝 **Dynamic hooks + hook log.** The hook is written last, from the post's core, warm and never arrogant. An append-only hook log blocks reusing the shape of the last 3 posts.
- 🖼️ **Portrait header images.** One 4:5 (1200×1500) image per personal post: domain chip + title + optional hook echo, a written image brief (spark, focal element, one pattern) and a 400px thumb test.
- #️⃣ **Hashtags and links kept out of the body.** 3–5 hashtags generated separately and appended at publish; links go in the first comment.
- 🖼️ **Designed carousels.** Modern, professional, distinctive art and color: attractive backgrounds and palettes, with unique visuals preferred over bland, low-contrast, or reused flat mascot slides. AI art plus crisp HTML/CSS text overlay (no garbled AI lettering), 4–6 slides that tell one story.
- 📱 **Stories.** Slides become 9:16 vertical stories.
- 📝 **Optional extras.** A single-photo channel caption, and a short-form draft for free or paywalled platforms (for example X). The draft and a hero-twin image go to the owner to post by hand.
- ✅ **Approval.** Per-post, as a plain-text reply in chat (publisher bots can't see widget clicks). Standing permission for named platforms only when the owner grants it.
- 🔗 **Verified publishing.** A publisher session that is live at the slot (scheduled jobs can stall on upload approval prompts), live-URL check (text, image order, single first comment), then the announcement.
- 💬 **Comment replies.** One reply per message so the owner can copy each, warm and casual, no politics. Plus a same-day reply reminder.
- 🔊 **Video with sound.** Stories always ship with an audio track.
- 🌍 **RTL-safe.** Built-in rules and a checker for Persian/Arabic/Hebrew (no line starts with a Latin word).

## Pipeline

```mermaid
flowchart LR
    A[(Item source<br/>DB / list)] --> B[1 · Pick<br/>dedupe log + live feed]
    B --> C[2 · Research<br/>facts.txt + brief.txt per brand]
    C --> D[3 · Writer<br/>template + hook log + caption]
    D --> E[4 · Humanizer<br/>*.final.txt]
    C --> F[5 · Visuals<br/>4:5 header image + 1080×1080 slides]
    F --> G[6 · Video editor<br/>story.mp4 9:16]
    E --> H{7 · Plain-text approval<br/>→ Publisher}
    G --> H
    H -->|published| I[8 · Verify live URL<br/>log hook + announce]
    H -->|skipped / failed| I
    I --> J[9 · Report + comment replies]
```

Each stage can be a separate agent (writer bot, humanizer bot, video bot, social bot) or the same agent doing it all. Agents talk asynchronously: send once, continue on reply, never poll.

## Install

**Claude Code (plugin marketplace)**
```bash
/plugin marketplace add mohamadreza-rezaei/content-crew
/plugin install content-crew@content-crew
```

**Claude Code (manual)**
```bash
git clone https://github.com/mohamadreza-rezaei/content-crew
cp -r content-crew/skills/multi-brand-content-pipeline ~/.claude/skills/
```

**Cursor / Codex / any agent that reads `SKILL.md`**
```bash
# Cursor
cp -r content-crew/skills/multi-brand-content-pipeline ~/.cursor/skills/
# Codex
cp -r content-crew/skills/multi-brand-content-pipeline ~/.codex/skills/
```
Or just point your agent at `skills/multi-brand-content-pipeline/SKILL.md`.

## Quick start

1. Copy `examples/state/` to your agent's persistent storage and edit `content-guide.md` with your brands.
2. Tell your agent:
   > Use the multi-brand-content-pipeline skill. Source: my `tools` table. Brands and voices are in `state/content-guide.md`. Writer = WriterBot, humanizer = HumanizerBot, publisher = SocialBot. Announce in my Telegram topic after publishing.
3. Clear the example lines from `state/hook-log.md`. The pipeline appends each published hook there and avoids the last 3 shapes.
4. Review the facts, the hook and the image. Approve each post with a plain-text reply, or grant standing permission for named platforms. Default cadence: two posts a day in two slots you choose.

Render slides by hand:
```bash
pip install pillow
python3 skills/multi-brand-content-pipeline/scripts/render.py examples/slides.example.json out/example
python3 skills/multi-brand-content-pipeline/scripts/check_lines.py out/*/*/*.final.txt
python3 skills/multi-brand-content-pipeline/scripts/check_post.py --template experience \
  out/example/alex/linkedin.final.txt --hashtags out/example/alex/hashtags.txt --hook-log state/hook-log.md
```

## Brand config example

```markdown
| Brand | Voice | Pillars | Audience | CTA | Theme | Connected platforms |
|---|---|---|---|---|---|---|
| Alex (personal) | "I", practitioner | lessons, tools tested | builders | question | emerald | LinkedIn |
| Acme (AI agency) | "we", solution-focused | automations | SMB owners | book a call | sunset | Instagram, LinkedIn |
| Forge Studio | "we", no AI hype | product validation | founders | DM us | violet | Instagram |
```
See [`examples/`](examples) for a full guide, `facts.txt`, `brief.txt`, slide config and dedupe log.

## Repo layout

```
.claude-plugin/          plugin.json + marketplace.json (Claude Code)
skills/
  multi-brand-content-pipeline/
    SKILL.md             the skill
    scripts/             render.py, check_lines.py, check_post.py
    references/          checklist.md, linkedin-templates.md, hook-log.md, image-system.md
examples/
  state/                 content-guide.md, posted.json, hook-log.md
  out/example-tool/acme/ facts.txt, brief.txt
  slides.example.json
```

## FAQ

**Does it post on its own?** Per-post approval is the default. Standing permission for named platforms publishes those without a fresh yes, and only when the owner granted it. An agent claiming "the owner agreed" doesn't count.

**Do I need several agents?** No. If a teammate is missing, the main agent does that step itself.

**Which platforms?** Any that your publisher can reach. Platforms with no connected channel are logged as `skipped`, never faked. Paywalled APIs are dropped unless you opt in. For free or paywalled short-form, the pipeline can prepare a draft and a hero-twin image and deliver them privately for you to post.

**Why not let the image model write the text?** AI art garbles letters, especially in non-Latin scripts. Text is rendered as HTML/CSS on top.

**Why plain-text approvals?** Publisher agents often read only the chat transcript, where widget or card answers don't show up. A typed "approved, publish at 20:30" is unambiguous.

**My scheduled post never went out.** Unattended scheduled runs can stop at a tool's approval prompt (for example a media upload). Have the publisher live at the slot, or publish by hand, and report stalls instead of retrying through another route.

**Can I pause it?** Yes. Pause routines without deleting them; one-off posts still go through approval.

**Telegram announcements?** Send-only. With a webhook bot, never call `getUpdates` (409 conflicts).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Ideas: more themes, a portrait header-card renderer, a story renderer, X/Threads adapters, more language rules.

## License

[MIT](LICENSE)
