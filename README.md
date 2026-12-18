# LLM-FV SFT dataset transfer

[Download the three single-session SFT archives and checksums](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261218-2500-all-sources)

| Archive | Reasoning | Rejection sampling | Trajectories | Parquet rows | Unique tasks | Full solves | Documentation trajectories |
|---|---|---|---:|---:|---:|---:|---:|
| `rs-original-256k.tar` | Original | Yes | 2,500 | 2,500 | 1,464 | 2,500 | 14 |
| `rs-reviewed-256k.tar` | Summarized and reviewed | Yes | 2,500 | 2,500 | 1,477 | 2,500 | 23 |
| `no-rs-original-256k.tar` | Original | No | 2,500 | 2,500 | 1,540 | 2,292 | 24 |

We used the split in `llm-fv/llm-fv-formal-repos/data/tasks.jsonl` at Gitea tag `release-82b822c81603de51c23b1a2a23e1bc6280c2752d`. The 2,567 eligible training tasks include 1,020 native Lean tasks, 876 ranked proofs, 538 translated tasks and 133 tasks proposed from documentation. The 583 evaluation tasks from LeanCIL, SampCert and Lean-Yjs remain held out. This selection covers ProofGen and Code+ProofGen only.

We reproduced the original draws with seed `20261218:<variant>` and replaced episodes that restarted the agent or resumed a previous workspace. The three variants needed 12, 17 and 14 replacements respectively. We sampled those uniformly without replacement from eligible unused trajectories in the same variant. Each conversation occupies one Parquet row. A single uninterrupted session remains eligible if it reaches a time, request or output limit. An API retry within a session does not count as an agent restart.

Across the three variants, 1,642 tasks occur in at least one and 1,361 occur in all three. Each archive contains `conversations.jsonl.zst`, `train.parquet` and `manifest.json`. The manifest records the sampling seed, source dataset, session filter, replacement counts and split release. The earlier 3,000-trajectory release uses a different split.
