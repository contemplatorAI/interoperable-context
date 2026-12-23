# Benchmarks

| Benchmark | Scope | Limitation |
| --- | --- | --- |
| [LongMemEval-V2](https://xiaowu0162.github.io/longmemeval-v2/) | Environment-specific recall, state tracking, workflows and failure awareness | Does not establish cross-provider portability |
| [AGENTS.md evaluation](https://arxiv.org/abs/2602.11988) | Coding task outcomes with and without repository context files | Results depend on repositories, agents and tasks |

LongMemEval-V2 reports accuracy and retrieval latency using a fixed reader. Use its methodology as inspiration rather than treating memory scores as interoperability certification.

For portability-specific experiments, see our [evaluation plan](interoperability-evaluation.md). No benchmark has been run by this repository yet.
