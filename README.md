# better-doc

> Make any document a transparent window to its meaning. An agent skill built on Pinker's **Classic Style** and Axios **Smart Brevity**.

![License: MIT](https://img.shields.io/badge/License-MIT-1f6feb.svg)
![type: agent-skill](https://img.shields.io/badge/type-agent--skill-111.svg)
![status: stable](https://img.shields.io/badge/status-stable-1f6feb.svg)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-111.svg)

Two complementary frameworks, one goal:

- **Classic Style** (Steven Pinker, after Thomas & Turner) — prose as a window: direct language, concrete over abstract, necessary content only, conclusions before justification.
- **Smart Brevity** (Axios) — structure for a reader who scans: a strong headline, one takeaway first, why it matters, then scannable detail.

## The one rule that matters most

**Brevity ≠ Deletion. Simplify the expression, preserve the meaning.** When shortening a document, especially a prompt, never silently drop a requirement, constraint, or piece of context. Before cutting anything, ask: does this carry a requirement? would removing it change the outcome? can I say it in fewer words instead of deleting? "This paragraph is long, delete it" is wrong. "This paragraph holds 3 requirements, rewrite as 3 bullets" is right.

## What's inside

- **[`SKILL.md`](SKILL.md)** — the review workflow: classify the document, check Smart Brevity structure, check Classic Style, fix word-level issues, report findings. Includes prompt-specific checks and a filler-to-cut table.
- **[`references/principles.md`](references/principles.md)** — the detailed principles behind the checklist.

## Use it

- "better doc" / "improve this writing" / "make this clearer"
- "tighten this prompt without losing requirements"
- "rewrite this update in Smart Brevity"

## Related skills

Part of a small family of open agent skills for trustworthy, clear communication:

- **[reduce-hallucination](https://github.com/zhichao1208/reduce-hallucination)** — audit LLM agents; ground, cite, abstain.
- **[better-doc](https://github.com/zhichao1208/better-doc)** — write with Classic Style + Smart Brevity (this repo).
- **[numbers](https://github.com/zhichao1208/numbers)** — make numbers meaningful, and show them cleanly.

When a document is full of figures, pair this with **numbers**; when it is an AI agent's output, pair it with **reduce-hallucination**.

## License

[MIT](LICENSE). Built on published methodology (Pinker; Axios); contains no proprietary or client material.
