<a href="https://www.irthlabs.com"><img src="assets/irth-labs-banner.png" alt="Irth Labs: find the numbers that are wrong, before they cost you. App security, AI evals, usage and cost tracking, data cleanup." width="100%"></a>

### Arthi Arumugam · Founder, [Irth Labs](https://www.irthlabs.com)

I find numbers that are wrong while nothing raises: eval scores, retrieval metrics, token usage, cost accounting, and the security checks AI-built apps skip.

**Irth Labs** turns that into two services:

- **Data Cleanup for AI.** We clean up the SharePoint, Drive, Notion and Confluence content that Copilot, Glean and RAG assistants answer from, so they stop quoting old, duplicated or conflicting files.
- **Security for AI-built apps.** We find and fix leaked keys, open database rules and broken billing logic in apps built with Lovable, Bolt, Replit, Cursor, v0 and Claude Code.

**[Caelo](https://caelo.sh)** is our free, open-source scanner for AI-built apps. One command, `npx caelo .`, runs entirely on your machine. It never uploads or executes your code and gives a plain-English fix for every finding. It also runs as an MCP server inside Cursor, Claude Code and Windsurf.
https://github.com/arthi-arumugam-git/caelo

---

**Open-source work behind Irth Labs.** 94 code pull requests across 60+ AI projects, 30 merged after maintainer review, 9 of them in the UK AI Security Institute's [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals). Others are merged in EleutherAI, AI2, TruLens, Pydantic, Mistral AI, dbt Labs, Haystack, LiveKit, Pipecat, Roboflow and Unsloth. Most of them include a test that fails on main.

- **AI safety and security evals:** AgentHarm, CyberSecEval 4, StereoSet and sycophancy scores that reported 0 when nothing was measured.
- **Retrieval and data quality metrics:** TruLens recall, precision and IR metrics that silently mis-scored.
- **AI cost and usage:** cached tokens miscounted in Pipecat, LiveKit, Haystack, mcp-use and more.

**[wrong-numbers](https://github.com/arthi-arumugam-git/wrong-numbers)**: a field guide to that defect class in LLM eval, tracing and cost libraries. Thirteen recurring shapes, each linked to the pull request that fixed it.

**[whatbroke](https://github.com/arthi-arumugam-git/whatbroke)**: diff an agent's behaviour between two runs of the same task. Tool calls, arguments, costs and outputs.

---

[irthlabs.com](https://www.irthlabs.com) · [caelo.sh](https://caelo.sh) · [Irth Labs on LinkedIn](https://www.linkedin.com/company/irthlabs/) · [YouTube](https://www.youtube.com/@irthlabs) · arthi@irthlabs.com
