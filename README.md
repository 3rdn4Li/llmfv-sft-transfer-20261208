# LLM-FV SFT dataset transfer

[Download the three single-session SFT archives and checksums](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261218-2500-single-session)

| Archive | Reasoning | Rejection sampling | Trajectories | Parquet rows | Unique tasks | Full solves |
|---|---|---|---:|---:|---:|---:|
| `rs-original-256k.tar` | Original | Yes | 2,500 | 2,500 | 1,451 | 2,500 |
| `rs-reviewed-256k.tar` | Summarized and reviewed | Yes | 2,500 | 2,500 | 1,466 | 2,500 |
| `no-rs-original-256k.tar` | Original | No | 2,500 | 2,500 | 1,524 | 2,301 |

Each trajectory contains one Agent session and occupies one Parquet row. We excluded entire episodes that restarted the Agent or resumed a previous workspace, even if the exported trajectory contained just one segment. An uninterrupted session remains eligible when it reaches a time, request or output limit. Retrying an individual API request within a session does not count as restarting the Agent.

We replaced 12, 16 and 14 trajectories respectively, using uniform sampling without replacement from the unused eligible trajectories in the same source variant. All other conversations were preserved. Across the three variants, 1,613 tasks occur in at least one and 1,361 occur in all three.

The split comes from `llm-fv/llm-fv-formal-repos/data/tasks.jsonl` at Gitea tag `release-82b822c81603de51c23b1a2a23e1bc6280c2752d`. LeanCIL, SampCert and Lean-Yjs remain held out. Excluding the 133 documentation-generated training tasks leaves 2,434 eligible ProofGen and Code+ProofGen tasks. The 583 evaluation tasks are unchanged. SpecGen is excluded.

Each archive includes `conversations.jsonl.zst`, `train.parquet` and `manifest.json`. The manifest records the sampling seed, source dataset, session filter, replacement counts and split release. The earlier 3,000-trajectory release uses a different split.
