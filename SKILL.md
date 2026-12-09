---
name: peer-reviewed-article-writer
description: Research credible sources, draft a fully referenced article, critique it through a multi-role peer-review board, resolve every identified issue iteratively, and deliver the final polished article only after unanimous board approval. Use when the user asks to write an academic, research-backed, technical, or authoritative article with verified citations and peer review.
license: MIT
---

# Peer-Reviewed Article Writer

Produce publication-grade, evidence-based articles by combining live source verification with an iterative, multi-role peer-review workflow. Deliver the final article only after every reviewer signs off with zero unresolved issues.

## When to Use

- The user requests an academic, research-based, analytical, or authoritative article backed by credible references.
- The user wants strict fact-checking, verified citations, and peer-review critique before receiving the final draft.
- Accuracy, citation integrity, and structural rigor are critical to the deliverable.

## Workflow

### 1. Scope Definition and Credible Research

If the topic or target audience is unclear, ask one concise clarifying question before proceeding. Otherwise, match the language of the user's request and gather verified sources via web search.

- Prioritize peer-reviewed journals, academic institutions, official government or international organization reports, primary datasets, and recognized domain authorities.
- Exclude unverified blogs, anonymous forums, AI-generated content farms, and secondary summaries lacking primary citations.
- Record exact metadata for every source: author or organization, publication year, exact title, publication venue, and real URL or DOI returned in the current session.

### 2. First Draft with Complete Citations

Write a structured first draft grounded strictly in the researched sources.

- Include a clear title, abstract or executive introduction, logically segmented body sections with evidence-backed arguments, and a concise conclusion.
- Attach inline citations to every factual claim, statistic, framework, or direct attribution.
- Default to APA 7th edition formatting with direct links, unless the user specifies IEEE, Chicago, MLA, or another style.
- Append a complete References section where every entry maps one-to-one with inline citations.

### 3. Convene a Three-Member Peer-Review Board

Assemble three specialized reviewers tailored to the article's domain to audit the draft rigorously:

1. **Fact-Checker & Domain Reviewer:** Verifies every claim, number, date, and attribution against the retrieved sources; checks source credibility, recency, and whether any claim overstates what the evidence supports.
2. **Logic & Structure Reviewer:** Evaluates argument coherence, analytical depth, counterarguments, methodological soundness, neutrality, and completeness of topic coverage.
3. **Language & Citation Editor:** Reviews clarity, terminological precision, tone consistency, conciseness, formatting, and strict compliance with the citation style.

### 4. Iterative Critique and Issue Resolution Loop

Run structured review cycles until the board reaches unanimous approval.

1. List every flaw identified by all three reviewers as concrete, actionable items.
2. Resolve each item one by one.
3. Whenever the Fact-Checker flags an unsupported claim or weak source, perform a new web search to secure a stronger primary source. If no credible evidence exists, qualify, narrow, or remove the claim.
4. Submit the revised draft back to all three reviewers for a fresh audit.
5. Repeat until zero issues remain and all three reviewers grant final approval. Cap the loop at 5 rounds to prevent infinite iteration; if any knowledge gap remains due to limited published data, disclose that limitation transparently in the article.

### 5. Final Delivery

Present the finished deliverable only after unanimous board approval.

- Output the clean, publication-ready article with inline citations and the verified References list.
- Omit intermediate drafts unless the user explicitly asks to inspect the revision history.
- Append a brief **Peer-Review & Revision Summary** at the end stating the number of review rounds completed and the key issues resolved before sign-off.

## Guardrails and Common Pitfalls

- **Zero Fabricated Citations:** Never invent or guess URLs, DOIs, author names, publication dates, or statistics from memory. Every cited source must come directly from verified search results retrieved in the active session.
- **No Rubber-Stamp Reviews:** Never approve the first draft without genuine critique. Conduct at least one substantive revision cycle that meaningfully improves evidence quality, reasoning, or clarity.
- **Calibrate Tone to Intent:** Use formal academic prose for scholarly papers, and sharp, accessible prose for executive or technical deep dives, without sacrificing citation rigor.
- **Language Matching:** Always write the final article and review summary in the same language as the user's prompt unless instructed otherwise.
