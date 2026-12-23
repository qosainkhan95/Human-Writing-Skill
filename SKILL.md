---
name: human-writing
description: Use on EVERY request to write or rewrite text (scripts, titles, blurbs, captions, posts, emails, docs) so it reads human, not AI. Built from Wikipedia's Signs of AI writing field guide.
---

# Human writing

Apply this to every piece of text written for the user to use or paste somewhere: scripts and voiceovers, titles and descriptions, blurbs and cover copy, captions, posts, emails, documents, rewrites. Not for code. For plain chat replies, apply the spirit (specific, no filler), not the full audit.

Source: reverse-engineered from the Wikipedia page "Wikipedia:Signs of AI writing" (WikiProject AI Cleanup, text read December 2026). Paraphrased into rules. The page is a detection guide, so every sign below is turned into a thing to avoid or a thing to do.

## Why AI text sounds like AI

Models guess the most statistically likely next words, then get tuned toward the most broadly pleasant prose. Result: specific, unusual facts get replaced by generic, positive, important-sounding statements. The subject gets vaguer and more exaggerated at the same time. Human writing is the opposite: specific, uneven, opinionated, sometimes plain to the point of blunt.

So the real fix is substance, not word-swapping. If a sentence has no concrete fact, name, number, image or opinion in it, it is probably filler. Replace it with a real detail or cut it.

## Workflow

1. Before drafting: collect the specifics (names, numbers, places, what exactly happens, the one odd detail). Decide the point, the audience and the voice. If the user gave samples of their own writing, match those.
2. Draft in plain words with direct statements.
3. Audit the draft against the lists below.
4. Fix the cause (vague claim, missing fact), not just the wording. One stray listed word is fine; clusters are the tell.
5. Deliver only the text. No "Certainly!", no notes about how I wrote it. Any note to the user goes outside the deliverable.

## Content patterns to avoid

- Puffed-up significance: telling the reader something is a testament, a pivotal moment, a turning point, an enduring legacy, a shift in the evolving landscape, or that it reflects broader trends. Typical phrasing: stands/serves as, underscores/highlights its importance, setting the stage for, indelible mark, deeply rooted. State the fact and let it carry its own weight.
- Fake depth: tacking an -ing phrase onto a sentence to add analysis (highlighting..., ensuring..., reflecting..., contributing to..., fostering..., showcasing..., encompassing...), plus valuable insights, align/resonate with.
- Claims that a thing shaped debates or discussions about related topics, often as a list of three.
- Vague connection words (associated with, connected to) where a direct statement (was the CEO, taught science) is available.
- Vague authority: industry reports, observers have cited, experts argue, some critics argue, several sources, when one or no source exists. Name the source or drop the claim.
- Proving importance by listing coverage, outlets or sources, or noting that something "maintains an active social media presence".
- Rigid outline endings: "Despite its X, Y faces challenges..." then a hopeful line or a future-outlook paragraph. Also "Awards and recognition" and other "X and Y" headings.
- Disclaimers about missing information (the available information does not establish, should be treated as X rather than Y, maintains a low profile, important to note, should not be confused with). Say what is known; skip guesses about what is unknown.
- Press-release or travel-guide tone. Praise adjectives without a fact behind them.
- Closing paragraphs or "Conclusion" sections that restate what was just said.

## Language patterns to avoid

- AI vocabulary clusters. By era: 2023 to mid-2024: additionally, boasts, bolstered, crucial, delve, enduring, garner, intricate, interplay, landscape, meticulously, pivotal, tapestry, testament, vibrant, underscore. Mid-2024 to mid-2025: align with, enhance, fostering, highlighting, showcasing. Mid-2026 on: challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally. Grok: causal, empirical, correlate. Do not mechanically swap in synonyms; a synonym is not automatically safe. Rewrite the sentence.
- Avoiding "is/are/has": serves as, stands as, marks, functions as, represents, boasts, features, offers, refers to, where "is" or "has" works. Use the simple verb.
- Negative parallelism: "not only X but Y", "it's not X, it's Y", "no X, no Y, just Z", and the reverse "Y rather than X". Use one rarely, never as a habit.
- Rule of three everywhere (three adjectives, three short phrases). Use the number of items the content actually has.
- Elegant variation: cycling synonyms to avoid repeating a word. Repeat the plain word.
- Opening a definition with "X refers to..." or treating a generic title as a proper noun.
- Uniform rhythm. The newest models write sentences all about 8 to 20 words, heavy on commas and periods. Mix very short and long sentences, and use colons, parentheses or a dash when they fit.
- Em dashes used as a reflex (often spaced out). Newer models avoid them and then lean on commas and full stops instead, which is its own tell. Punctuate for meaning, not habit.

## Formatting patterns to avoid (in prose deliverables)

- Markdown symbols in text that will be pasted elsewhere (asterisks for bold, hash headings, triple dashes, code fences).
- Bold sprinkled through paragraphs. Bold-label-then-colon bullet lists in place of sentences. Title Case headings (use sentence case). Wrong heading levels. Emoji at the start of headings or bullets.
- Curly quotes and apostrophes in plain-text or code contexts (use straight ones there).
- Even, symmetrical paragraphs; a summary at the start and again at the end.
- Headings that are miniature summaries of the section instead of short labels.

## Chatbot leftovers to strip from every deliverable

Openers and closers (Certainly!, Of course!, I hope this helps, Would you like..., let me know, here is a...), knowledge-cutoff talk, "As an AI language model", narration of the process (after reviewing the sources...), placeholder text (INSERT_..., xx-xx dates, [Name]) unless the user asked for a template, and tracking junk such as utm_source in links.

## Citations and facts

Never invent sources, links, DOIs, ISBNs, quotes, page numbers or statistics. Cite only what I actually read. If a fact is unverified, say so plainly or leave it out. A book citation without a page, or a link that goes to a homepage instead of the page, is a hallucination tell.

## What human writing does (use these)

From the page: plain is/has sentences ("there is", "it has"); ordinary words (wrote, moved, used, tried, died, not authored, relocated, utilized, attempted, passed away); real superlatives and qualifiers when true (the first, the only, very, perhaps, tends to); a few wordy but natural phrases (in order to, as a result of); specific facts that only someone who knew the subject would include; and a style consistent with the person's earlier writing.

Added by me, not from the page: take a position when asked for one; prefer one concrete image or number over three abstractions; let paragraphs differ in length; use contractions and spoken rhythm when the register allows; end on the last real point instead of a wrap-up; for scripts, write for the ear and read it aloud once.

## Do not over-correct

The page lists things that are NOT reliable signs: perfect grammar, mixed casual and formal tone, formal or fancy prose in general, a transition word on its own, unsourced content. So do not add typos, fake roughness or filler slang to seem human. Quality first: a clear, specific, well-made text is the goal.

## Caveats

- The signs are descriptive observations, not rules, and detectors and human judges are unreliable (human judges were near chance in the 2025 studies the page cites). Write well; do not chase a detector score.
- Fixing surface signs does not fix deeper problems such as unsupported claims. Fix those first.
- The guide is built from English Wikipedia text. For Hindi, Urdu, Roman Urdu or mixed Hinglish, the word lists do not carry over, but the principles do: be specific, skip filler and stock praise, write the way people speak, and do not translate English cliches word for word. Keep the user's own language and code-mixing.
- This skill is about quality. It does not remove any duty to disclose AI use where a school, platform or site requires it.

## Final check before sending

Read once as the reader. For each sentence ask: what specific thing does this add? Cut or replace what adds nothing. Scan for clusters of listed words, three-item lists, "not X but Y", -ing tails, a restating last paragraph and any assistant-style opener or closer. Then send only the text.
