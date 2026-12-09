### Arthi Arumugam · Founder, [Irth Labs](https://www.irthlabs.com)

I work on one kind of bug: a number comes out wrong and nothing raises. Eval scores, token counts, AI bills, and the access checks AI-built apps skip. Nothing crashes, so nobody looks.

**Speaking at PyData Global 2026:** [The numbers were wrong and nothing crashed](https://pretalx.com/pydata-global-2026/talk/9EEWWY/)

---

**Open-source work.** 91 pull requests across 51 organisations, 29 merged after maintainer review, 9 of them in the UK AI Security Institute's [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals). Others are merged at EleutherAI, AI2, TruLens, Pydantic, Mistral AI, dbt Labs, Haystack, LiveKit, Pipecat, Roboflow and Unsloth. Each fix ships a test that fails before it and passes after.

- **Evals:** sycophancy, AgentHarm and CyberSecEval scores that reported 0 when nothing was measured.
- **Retrieval metrics:** TruLens recall, precision and IR metrics that silently mis-scored.
- **Cost:** cached tokens left out of totals in Pipecat, LiveKit, Haystack, mcp-use and more.

| Project | What it does |
|---|---|
| [wrong-numbers](https://github.com/arthi-arumugam-git/wrong-numbers) | Field guide to the defect class. Thirteen shapes, each linked to the fix. |
| [whatbroke](https://github.com/arthi-arumugam-git/whatbroke) | Diff an agent's behaviour between two runs: tool calls, arguments, costs, outputs. |
| [cachecheck](https://github.com/arthi-arumugam-git/cachecheck) | `uvx cachecheck .` finds token totals that leave out Anthropic's prompt cache. |
| [Caelo](https://github.com/arthi-arumugam-git/caelo) | `npx caelo .` finds leaked keys and open database rules in AI-built apps. Free, local, CLI and MCP server. |

---

**Irth Labs** fixes this for teams: business data cleaned up for AI assistants, and security and cost fixes in AI-built products. We write and test every fix and ship it with your team.

[irthlabs.com](https://www.irthlabs.com) · [caelo.sh](https://caelo.sh) · [LinkedIn](https://www.linkedin.com/company/irthlabs/) · [YouTube](https://www.youtube.com/@irthlabs) · arthi@irthlabs.com
