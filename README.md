# Peer-Reviewed Article Writer (Agent Skill)

An open AI Agent Skill that turns any web-enabled AI assistant into a rigorous research and editorial pipeline. Instead of generating a one-shot draft, the agent researches credible primary sources, writes a fully referenced article, subjects it to a three-member peer-review board, resolves every critique iteratively, and delivers the final article only after unanimous approval.

## How It Works

1. **Live Source Research:** Finds credible primary sources (peer-reviewed papers, institutional reports, authoritative publications) and verifies real URLs/DOIs.
2. **Referenced Drafting:** Writes a structured draft with inline citations (APA 7th by default) and a matched reference list.
3. **Multi-Role Peer Review:** Audits the draft from three perspectives:
   - **Fact-Checker & Domain Reviewer** (evidence accuracy & source credibility)
   - **Logic & Structure Reviewer** (argument strength, depth, neutrality)
   - **Language & Citation Editor** (clarity, terminology, citation compliance)
4. **Iterative Revision Loop:** Fixes every flagged issue one by one, re-searching sources when needed, until all three reviewers approve (up to 5 rounds).
5. **Clean Delivery:** Outputs the final publication-ready article plus a concise peer-review summary.

## Installation

Copy `SKILL.md` into your agent's skills directory:

- **Claude Code / Open Agent Skills:** `.claude/skills/peer-reviewed-article-writer/SKILL.md`
- **Project-level custom skills:** `./skills/peer-reviewed-article-writer/SKILL.md`

## Example Prompts

- *"Using peer-reviewed-article-writer, write a research article on the economic impact of open-weight AI models in enterprise software."*
- *"Write a peer-reviewed technical article comparing solid-state and lithium-ion batteries using IEEE citations."*

## License

MIT
