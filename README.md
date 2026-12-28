# hormozi-content

A Claude Agent Skill that writes hooks, scripts, titles, and sales copy in Alex and Leila Hormozi's actual measured voice, not a generic impression of it.

## What this is built on

Derived by scraping and analyzing every public YouTube video from Alex Hormozi (364 videos, 2.6M transcript words) and Leila Hormozi (233 videos, 1.1M words), then measuring which words, hooks, and structures actually recur. Where this skill states a pattern, that pattern was counted in the corpus, not recalled from memory.

The corpus correction: the famous book frameworks are nearly absent from the videos. "Grand slam offer" appears 14 times in 2.6M words. What actually saturates it is plainer: price, skill, process, content, decision, focus, leverage, constraint.

## What's inside

- `SKILL.md` — the method: finding the one person, earning the next 10 seconds, numbered delivery, the honesty constraint on using real numbers only
- `references/hooks.md` — 9 measured hook formulas with real openings from the corpus
- `references/voice.md` — phrase-level signatures for Alex vs. Leila, and which to write as for a given topic
- `references/structures.md` — full architectures for short-form, long-form, and case-study pieces

## How to use it

Drop this folder into `~/.claude/skills/hormozi-content` to use it as a Claude Code skill, or hand the markdown files to any LLM as a writing-style reference.

## The one rule that matters

Never fabricate revenue figures, client counts, or credentials. Use the real numbers of whoever you're writing for, or leave a marked placeholder. Fabricated specifics are the fastest way to destroy the credibility the hook is borrowing in the first place.
