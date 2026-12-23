# Human Writing Skill

An agent skill that makes AI-written text read like a person wrote it.

Most "humanizer" tools swap words. This skill takes the other route: AI text sounds like AI because it replaces specific facts with generic, important-sounding filler. Fix the substance and the surface mostly fixes itself.

The rules are reverse-engineered from Wikipedia's field guide [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup). That page is a detection guide. Every sign it lists is turned here into something to avoid or something to do while drafting.

## What it does

- Collects the specifics before drafting: names, numbers, places, the one odd detail.
- Drafts in plain words with direct statements.
- Audits the draft against known AI patterns: puffed-up significance, fake depth, vague authority, AI vocabulary clusters, negative parallelism ("not X, it's Y"), rule-of-three habits, chatbot leftovers.
- Fixes the cause, not just the wording. A sentence with no concrete fact in it gets a real detail or gets cut.
- Keeps the writer's own voice, language, and code-mixing. Principles carry over to Hindi, Urdu, and Roman Urdu even where the English word lists do not.

## What it does not do

- It does not add typos or fake roughness to seem human. Perfect grammar is not an AI tell.
- It does not chase detector scores. Detectors and human judges are unreliable; the goal is clear, specific, well-made text.
- It does not remove any duty to disclose AI use where a school, platform, or site requires it.

## How to use

`SKILL.md` is a self-contained skill file. Drop it into your agent's skills folder, or paste its contents into your system prompt or project instructions. It triggers on requests to write or rewrite text: scripts, titles, blurbs, captions, posts, emails, documents.

See [examples/before-after.md](examples/before-after.md) for short before and after samples.

## Status

Early version, built and tested on a real project: a four-volume manga whose 2,004 lines of dialogue and narration were scanned with this skill. 51 lines were flagged, 44 changed, the rest left alone. That ratio is the point. Most lines were already fine, and the skill says so instead of rewriting for the sake of it.

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE). Source attribution in [NOTICE.md](NOTICE.md).
