# Landing Page CRO Skill

A portable agent skill for evidence-aware landing-page audits across seven conversion levers: Trust, Familiarity, Identity, Proof, Simplicity, Justification, and Urgency.

The framework is inspired by Logan Gott's article, [“The Psychology Behind Why People Buy”](https://x.com/logantgott/status/2131426266070856146?s=46). This project is an independent implementation and is not affiliated with or endorsed by Logan Gott. It translates the seven levers named in the request into a practical audit workflow; it does not reproduce the article. The article describes eight psychological factors, while this skill operationalizes the requested seven.

## What it does
- Provides a step-by-step audit process and consistent 0–5 rubric.
- Requires page-based evidence, uncertainty labels, prioritization, and testable recommendations.
- Includes an output template and illustrative example.
- Prohibits invented testimonials, claims, scarcity, or conversion guarantees.

## Install / use
1. Copy `SKILL.md` into the instructions/skills location supported by your agent, or provide its contents as the agent's system/developer instructions.
2. Give the agent the page URL or page copy/screenshots, audience, offer, intended action, acquisition source, device, and constraints.
3. Review the audit, substantiate claims, and validate recommendations with real analytics and experiments.

No runtime, dependency, or MCP server is required. If an agent cannot access a URL, provide the page content or screenshots. The skill does not authorize form submission, purchases, or production edits.

## License
MIT. See [LICENSE](LICENSE).
