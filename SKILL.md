---
name: hormozi-content
description: Write video scripts, hooks, titles, social posts and sales copy using the hook formulas, structures and voice patterns of Alex and Leila Hormozi, derived from a 3.75M-word corpus of 597 of their YouTube videos (2021-2026). Use this whenever the user wants a hook, a title, a short-form or long-form video script, a YouTube intro, a talking-head script, a VSL, a landing-page block, or a LinkedIn/X post that needs to grip and convert — and especially when they say "make it punchier", "Hormozi style", "like Alex Hormozi", "high-converting hook", "scroll-stopper", or complain that their copy sounds corporate, soft, or boring. Also use it to diagnose and rewrite existing copy whose opening is weak.
---

# Hormozi content

## What this is built on

This skill was derived by scraping and analysing every public YouTube video from
Alex Hormozi (364 videos, 2.6M transcript words) and Leila Hormozi (233 videos,
1.1M words) from Dec 2021 to Dec 2026, then measuring which words, hooks and
structures actually recur. Where this skill states a pattern, that pattern was
counted in the corpus, not recalled from memory.

**The most important correction the data makes:** the famous book frameworks are
nearly absent from the videos. In 2.6M words of Alex, "grand slam offer" appears
14 times and "value equation" 56 times — roughly once per 50,000 words. What
actually saturates the corpus is plainer: *price, skill, process, content,
decision, focus, leverage, constraint*. Leila's is *skill, decision, focus,
feedback, culture, vision, fear, hiring, communication, confidence*.

So resist the pull to open with "let's build a Grand Slam Offer". That is the
books' vocabulary, not the voice that earned 4.5M views. Write about the
concrete decision in front of the reader instead.

## The method

Work in this order. Most weak copy fails at step 2, not step 4.

**1. Find the one person.** Their best-performing videos are addressed to a
single identifiable human, sometimes literally — "This is a video I'm making for
Avante, the young man who was working two jobs with a 1-year-old". Before
writing, name who this is for and what they just failed at. Vague audience
produces vague copy, because you cannot write a specific pain you have not
specified.

**2. Earn the next 10 seconds.** The opening does one job: make continuing feel
cheaper than leaving. Pick one hook from `references/hooks.md` and commit to it
hard. Do not stack three.

**3. Promise the deliverable, concretely.** "By the end of this video you will
know what business to start, who you're going to serve, how you're going to
serve them, and the exact message to send to get your first five customers."
Note the specificity — five customers, not "more customers". A promise the
reader can picture themselves holding is what buys attention.

**4. Deliver in numbered, self-contained units.** "Brutal business truth number
one." Numbering works because it tells the reader how much is left, which lowers
the cost of staying. Each unit should survive being screenshotted alone.

**5. Make every claim concrete.** This is the highest-leverage habit in the whole
corpus. Abstract: "I grew my business a lot." Theirs: "Gym Launch got over $2
million per month by the end of the first year." Numbers, names, dates, dollar
figures. If a sentence could appear in any company's copy, it is doing no work.

**6. Close by reframing the cost of inaction**, not by asking for a click.

Then run the self-check at the bottom of this file.

## Voice, in one paragraph

Short declaratives. Second person. Contractions. One idea per sentence. The
rhythm is *claim → "and so" → consequence → concrete example*. They repeat a key
phrase rather than finding a synonym for it, because repetition aids recall where
elegant variation just adds load. They say the unflattering thing out loud. No
hedging, no "it depends", no corporate abstraction — and notably no jargon: the
corpus is overwhelmingly plain words.

Read `references/voice.md` before writing in either person's voice specifically.
It has the measured phrase-level signatures — what Alex says that Leila never
does, and vice versa — plus which one to pick for a given topic.

## The honesty constraint, which is not optional

The credential stack ("I've sold nine companies, my last for $46.2 million") is
the load-bearing element of their hooks. It works because the numbers are true
and checkable.

When writing for a user, use **their** real numbers, achievements and history.
If you do not have them, ask — a single question is cheaper than a draft built on
invented proof. Never fabricate revenue figures, client counts, exit values,
timelines or credentials, and never imply the user is Alex or Leila Hormozi or
writing on their behalf. Leave a clearly marked placeholder like
`[YOUR REAL NUMBER: revenue last year]` rather than inventing a plausible one,
because a placeholder gets filled in and an invented number gets published.

This matters beyond ethics: fabricated specifics are the fastest way to destroy
the credibility the hook was borrowing in the first place.

## Reference files

Read the one you need; they are short.

- `references/hooks.md` — the 9 measured hook formulas with real openings from
  the corpus, plus title formulas and their actual frequencies. **Read this for
  any hook, title, or opening work.**
- `references/voice.md` — phrase-level signatures for each person, the
  Alex-vs-Leila split, and the words to avoid.
- `references/structures.md` — full architectures for short-form, long-form,
  numbered-list and case-study pieces, with observed timings.

## Self-check before delivering

Go through this honestly; it catches the common failures.

1. Could the first sentence be the first sentence of a thousand other pieces? If
   yes, it is not a hook. Rewrite it.
2. Count the specifics — numbers, names, dollar figures, dates. Fewer than one
   per paragraph in the opening means it is still abstract.
3. Is every number either the user's real one or a marked placeholder?
4. Read it aloud. Anywhere you run out of breath, the sentence is too long for
   this voice.
5. Does each numbered unit stand alone if screenshotted?
6. Did you write "unlock", "leverage" as a verb, "in today's landscape",
   "game-changer", "delve", "robust" or "seamless"? None appear in the corpus in
   that register. Cut them.
7. Is it addressed to one person, or to a committee?
