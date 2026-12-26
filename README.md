# Bounded Delegation

**Why AI Coding Agents Are Breaking Software Engineering (And What to Do About It)**

Matheus Bastos Neves · Independent Researcher · [linkedin.com/in/matheusbn](https://www.linkedin.com/in/matheusbn/)

AI coding agents write code fast, but team-level delivery is getting less stable: review
queues are growing, pull requests are bigger and less reviewed, bug rates are rising.
Verification, not generation, is the bottleneck now. This repo holds two things:

- A **blog post** making that case in plain language, and introducing the **Bounded Delegation
  Hypothesis**: teams that keep both human-owned intent before the work and
  executable evidence after it, whose claims a person can read, will accumulate debt more slowly
  than teams that keep one bound or neither. It has not been tested yet.
- The **full academic paper** behind it: a multivocal review of eleven agent-oriented
  development techniques, a formal model with seven falsifiable sub-hypotheses, a reading of its two bounds as
  boundary objects (building on agile requirements engineering), an evaluation
  agenda, and a contrast with the software engineering canon (Brooks, Sommerville, Parnas,
  Naur, the Agile Manifesto).

The paper is a **living article**: an AI agent scans new sources and drafts each version by the
procedure in Section 3.5, and the author supervises and approves what is published.

- 🌐 **Read the blog post:** <https://mtheus.github.io/bounded-delegation/>
- 📖 **Read the full paper:** <https://mtheus.github.io/bounded-delegation/article.html> · [PDF](./paper/main.pdf)
- 📐 **Companion paper (working draft):** *Metrics as Failure Detectors: Which Lose and Which Gain Relevance When Agents Write Code* · [PDF](./drafts/metrics/metrics.pdf)
- 💼 **Author:** [linkedin.com/in/matheusbn](https://www.linkedin.com/in/matheusbn/)

## Repository layout

```
.
├── index.html            the blog post, for GitHub Pages (homepage)
├── article.md             the same blog post, in Markdown (for GitHub browsing/social sharing)
├── article.html            the FULL academic paper, converted to HTML for free online reading
├── .nojekyll               disables Jekyll processing — this is a hand-written static site
├── AGENTS.md              notes for coding agents: study goal and source-of-truth rules
├── CLAUDE.md              imports AGENTS.md for Claude Code
├── paper/
│   ├── main.tex             the full academic paper — the canonical source
│   ├── main.pdf             compiled PDF (builds cleanly, 59 pages)
│   └── README.md            build instructions
├── drafts/
│   └── metrics/             companion paper on metrics, a working draft (metrics.tex, metrics.pdf)
└── LICENSE                  CC0 1.0 (public domain)
```

`index.html` and `article.md` are the same blog post in two formats; edit one, then mirror the
change in the other. `article.html` is a separate, full HTML conversion of `paper/main.tex` —
the actual academic paper, not the blog post. If you revise the paper's argument, edit
`paper/main.tex` first, then regenerate `article.html` and `paper/main.pdf`.

Revisions are drafted and discussed in a Claude Docs copy of the paper; agreed changes are
ported into `paper/main.tex`, which stays the source of truth. `AGENTS.md` gives coding agents
the study's goal and the same rules.

## License

[CC0 1.0](./LICENSE) — public domain.
