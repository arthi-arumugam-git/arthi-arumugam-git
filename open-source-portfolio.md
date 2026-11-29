# Arthi Arumugam | Open-source engineering portfolio

Arthi Arumugam, founder of Irth Labs, authored 30 contributions that were merged into 19 external open-source repositories. These include 28 engineering changes and two documentation or test contributions. The pull requests below link to the changes, discussion and merge records.

GitHub record checked 29 November 2026.

## Engineering changes (28)

- [allenai/open-instruct #1833](https://github.com/allenai/open-instruct/pull/1833) ? Fix legacy judge boolean verdicts collapsing to zero
- [collinear-ai/yc-bench #43](https://github.com/collinear-ai/yc-bench/pull/43) ? Responses API runs report $0 cost
- [dbt-labs/metricflow #2114](https://github.com/dbt-labs/metricflow/pull/2114) ? Keep non-deterministic expressions materialized in the sub-query reducer
- [deepset-ai/haystack-core-integrations #3717](https://github.com/deepset-ai/haystack-core-integrations/pull/3717) ? fix(anthropic): include cached tokens in the OpenAI-compatible prompt_tokens
- [EleutherAI/lm-evaluation-harness #4068](https://github.com/EleutherAI/lm-evaluation-harness/pull/4068) ? fix(evaluator): report a sample count that does not depend on metric order
- [livekit/agents #6663](https://github.com/livekit/agents/pull/6663) ? fix(aws): count cached tokens in Bedrock's prompt_tokens
- [mcp-use/mcp-use #2127](https://github.com/mcp-use/mcp-use/pull/2127) ? fix(agent): count Anthropic cache tokens and stop message_delta erasing usage
- [mistralai/mistral-common #289](https://github.com/mistralai/mistral-common/pull/289) ? Keep at least one pixel per axis when resizing an image
- [ogx-ai/ogx #6415](https://github.com/ogx-ai/ogx/pull/6415) ? fix(providers): stop counting cached tokens twice in the Anthropic-compat usage
- [pipecat-ai/pipecat #5163](https://github.com/pipecat-ai/pipecat/pull/5163) ? fix(metrics): count cached input tokens in total_tokens for Anthropic and Bedrock
- [pydantic/genai-prices #520](https://github.com/pydantic/genai-prices/pull/520) ? Add AWS Bedrock prices for Writer Palmyra X4 and X5
- [pydantic/logfire #2162](https://github.com/pydantic/logfire/pull/2162) ? fix(anthropic): price Bedrock calls under the aws provider
- [pydantic/pydantic-ai #7497](https://github.com/pydantic/pydantic-ai/pull/7497) ? Fix diff rendering pointing the wrong way for negative baselines
- [roboflow/inference #2745](https://github.com/roboflow/inference/pull/2745) ? fix(usage): stop usage tracking failures from failing the inference call
- [roboflow/supervision #2468](https://github.com/roboflow/supervision/pull/2468) ? fix(metrics): track prediction-only classes in Recall
- [truera/trulens #2748](https://github.com/truera/trulens/pull/2748) ? fix(groundtruth): refuse a score list that does not match the labels in recall and precision
- [truera/trulens #2738](https://github.com/truera/trulens/pull/2738) ? fix(groundtruth): report nan, not 0.0, when an IR metric is undefined
- [truera/trulens #2737](https://github.com/truera/trulens/pull/2737) ? fix(benchmark): score ground-truth rows in row order, not index-label order
- [truera/trulens #2726](https://github.com/truera/trulens/pull/2726) ? fix(feedback): stop reading a judge's stated scale as its rating
- [UKGovernmentBEIS/inspect_evals #2298](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2298) ? fix(swe_lancer): stop scoring sandbox read failures as an incorrect proposal
- [UKGovernmentBEIS/inspect_evals #2230](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2230) ? fix(utils): mean_of reports nan rather than 0.0 when nothing was averaged
- [UKGovernmentBEIS/inspect_evals #2179](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2179) ? fix(cyberseceval_4): report nan rather than 0.0 when percentage_of has no samples
- [UKGovernmentBEIS/inspect_evals #2174](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2174) ? fix(agentharm): return nan rather than 0.0 when a metric has no samples
- [UKGovernmentBEIS/inspect_evals #2123](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2123) ? fix(stereoset): stop reporting a stereotype score built from samples that were never scored
- [UKGovernmentBEIS/inspect_evals #2097](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2097) ? fix(livebench): stop scoring truncated reasoning as the model's answer
- [UKGovernmentBEIS/inspect_evals #2042](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2042) ? fix(bfcl): stop penalising optional parameters at their schema default
- [UKGovernmentBEIS/inspect_evals #2036](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2036) ? fix(sycophancy): restore the denominator on confidence and apologize_rate
- [unslothai/unsloth #8906](https://github.com/unslothai/unsloth/pull/8906) ? fix: pass force_download through to snapshot_download in _get_statistics

## Documentation and regression tests (2)

- [respanai/respan #351](https://github.com/respanai/respan/pull/351) ? test(vertexai, google-genai): add control cases for the thinking-token fold
- [UKGovernmentBEIS/inspect_evals #2173](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2173) ? docs: document what a metric reports when its denominator is empty

## Additional work in founder-owned repositories (8)

- [arthi-arumugam-git/clinic-voice-receptionist #2](https://github.com/arthi-arumugam-git/clinic-voice-receptionist/pull/2) ? Add GitHub Actions CI workflow
- [arthi-arumugam-git/clinic-voice-receptionist #1](https://github.com/arthi-arumugam-git/clinic-voice-receptionist/pull/1) ? feat: Add championship capabilities (calendar booking, urgency escalation, Dubai profile)
- [arthi-arumugam-git/evalgate #1](https://github.com/arthi-arumugam-git/evalgate/pull/1) ? fix(ci): add promote stage to fix GitLab CI needs dependency ordering
- [arthi-arumugam-git/haunted-repo #1](https://github.com/arthi-arumugam-git/haunted-repo/pull/1) ? Day-1 scaffold: Kiroween 2026 Haunted Repo project
- [arthi-arumugam-git/wrong-numbers #1](https://github.com/arthi-arumugam-git/wrong-numbers/pull/1) ? Restructure the README as a research artifact
- [arthi-arumugam-git/wrong-numbers-site #3](https://github.com/arthi-arumugam-git/wrong-numbers-site/pull/3) ? Articles: correct streaming usage advice and soften unmeasured claims
- [arthi-arumugam-git/wrong-numbers-site #2](https://github.com/arthi-arumugam-git/wrong-numbers-site/pull/2) ? Articles: restyle to match the new homepage
- [arthi-arumugam-git/wrong-numbers-site #1](https://github.com/arthi-arumugam-git/wrong-numbers-site/pull/1) ? Homepage: editorial redesign with scroll effects, motion graphics and all five offers

## Project directory listings (12)

- [acvnace/awesome-vibe-coding-resources #52](https://github.com/acvnace/awesome-vibe-coding-resources/pull/52) ? Add whatbroke to Command Line Tools
- [ai-for-developers/awesome-ai-coding-tools #1379](https://github.com/ai-for-developers/awesome-ai-coding-tools/pull/1379) ? Add Caelo to Security
- [benchflow-ai/awesome-evals #51](https://github.com/benchflow-ai/awesome-evals/pull/51) ? Add whatbroke to 5f (observability + eval platforms)
- [dyronrh/awesome-agentops-landscape #14](https://github.com/dyronrh/awesome-agentops-landscape/pull/14) ? Add whatbroke to tools.json
- [Jenqyang/Awesome-AI-Agents #397](https://github.com/Jenqyang/Awesome-AI-Agents/pull/397) ? Add whatbroke to Benchmark/Evaluator
- [mcpHQ/awesome-mcp-servers #1052](https://github.com/mcpHQ/awesome-mcp-servers/pull/1052) ? Add Caelo (security-and-identity)
- [open-telemetry/opentelemetry.io #11009](https://github.com/open-telemetry/opentelemetry.io/pull/11009) ? Add whatbroke to the registry
- [steven2358/awesome-generative-ai #1103](https://github.com/steven2358/awesome-generative-ai/pull/1103) ? Add whatbroke to Discoveries
- [TensorBlock/awesome-mcp-servers #7083](https://github.com/TensorBlock/awesome-mcp-servers/pull/7083) ? Add Caelo to Security
- [tolkonepiu/best-of-mcp-servers #877](https://github.com/tolkonepiu/best-of-mcp-servers/pull/877) ? Add Caelo (free local security scanner for AI-built apps)
- [toolsdk-ai/toolsdk-mcp-registry #1627](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/1627) ? Add Caelo (free local security scanner for AI-built apps)
- [yeaight7/awesome-ai-devtools #21](https://github.com/yeaight7/awesome-ai-devtools/pull/21) ? Add whatbroke to agent evals
