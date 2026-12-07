# Changelog

## 0.3.0 (2026-12-07)
- Personal LinkedIn now uses exactly one of four templates: `experience` (8–15 lines), `tool_intro` (6–12), `news` (5–10), `how_to` (7–15). New `references/linkedin-templates.md`.
- Line 1 is a short domain label in the post's language (no Latin first line in RTL posts); the hook starts on line 2. Topics can be any field the person works in or is learning, not only AI.
- Hook rules: written last, from the post's core (never a side setup detail), warm and never arrogant, lecturing or self-pitying, no habitual sentence starters, and no shape shared with the last 3 published posts. New `references/hook-log.md` with a 12-shape menu, candidate procedure and append-only log format.
- Hashtags: 3–5, generated separately into `hashtags.txt` and appended after a blank line (replaces "hashtags after a label line"). Links always go in `first-comment.txt`.
- Images: personal posts get one portrait 4:5 (1200×1500) image with a domain chip + title + optional hook echo, a mandatory image brief (spark, focal element, one pattern, relationships) and a 400px thumb test. New `references/image-system.md`.
- Honest framing: real use stated as experience with the owner's real duration; docs-only cases framed as a first look; never claim results the person didn't give. No employer/company/client mentions in personal posts.
- Approvals are plain-text replies in chat (publisher agents can't see widget answers); approval menus limited to hook and image.
- Publishing: prefer a publisher session that is live at the slot over unattended scheduled jobs, which can stall on upload approval prompts. Verify the live URL (text, image order, single first comment) before reporting; log the hook after publish.
- Cadence: two posts a day in configurable slots; an owner-named time wins.
- Comment-reply workflow: one reply per message for easy copying, warm and casual, no politics; same-day reply reminder.
- Videos must include an audio track (checked with ffprobe). Routines can be paused without being deleted. Never edit a post after publishing.
- Scripts: `check_lines.py` allows a trailing hashtag line (`--strict` to disallow); new `check_post.py` checks the label, template line range, links in body, hashtag count and prints the last 3 hook shapes.
- Examples: content guide updated (templates, slots, label vocabulary, hashtag rule); new `examples/state/hook-log.md`. Checklist expanded.

## 0.2.0 (2026-10-26)
- Experience-first voice mandatory for Writer/Humanizer handoffs (ban README/intro framing).
- Higher visual bar for carousel slides; unique art preferred over reused flat mascot art.
- Optional channel caption + short-form draft outputs; short-form image = hero twin, not a new composition.
- Standing permission supported for named platforms; draft-to-owner path for free/paywalled short-form (e.g. X).
- Post-publish: channel single-photo + private short-form delivery alongside topic announcement.
- Default schedule guidance: twice a day (flexible), not 2–3.
- Checklist and folder layout updated for extras and experience voice.

## 0.1.1 (2026-10-24)
- Experience-first copy. Posts and captions lead with installed, used-for-a-while experience, then the tool. They read as practitioner notes, not tool intros or a product pitch. No invented anecdotes; use docs or first-run framing only when that is the honest experience.
- Higher bar for slide art. Backgrounds and color palettes should be modern, professional, distinctive and attractive. Prefer unique art, and redo bland, low-contrast, or reused flat mascot slides.
- Pre-handoff checklist and README Why section updated to match. Skill body synced to the owner's latest pipeline text.

## 0.1.0 (2026-10-23)
- First release: `multi-brand-content-pipeline` skill (9-stage pipeline, dedupe, fact files, writer → humanizer → video → publisher handoffs, approval gate, post-publish announcement).
- `render.py` carousel renderer with 3 themes and hero/card/cta layouts.
- `check_lines.py` RTL line-start checker, pre-handoff checklist.
- Claude Code plugin + marketplace manifests, example brand guide, facts, brief, slide config and dedupe log.
