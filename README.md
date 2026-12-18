# LLM-FV SFT dataset transfer

[Download the three 2,500-trajectory archives and checksums](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261218-2500)

| Archive | Reasoning | Rejection sampling | Trajectories | Unique training tasks | Parquet rows |
|---|---|---|---:|---:|---:|
| `rs-original-256k.tar` | Original | Yes | 2,500 | 1,462 | 2,511 |
| `rs-reviewed-256k.tar` | Summarized and reviewed | Yes | 2,500 | 1,476 | 2,519 |
| `no-rs-original-256k.tar` | Original | No | 2,500 | 1,543 | 2,510 |

SFT and RL share the `split` field in `llm-fv/llm-fv-formal-repos/data/tasks.jsonl` at Gitea tag `release-82b822c81603de51c23b1a2a23e1bc6280c2752d`. LeanCIL, SampCert and Lean-Yjs are reserved for evaluation. The index contains 2,567 train and 583 eval tasks across ProofGen and Code+ProofGen. SpecGen is excluded.

Each variant was sampled independently from its full 256K source after matching each trajectory's `task_id` to the training split. Sampling was uniform without replacement at the trajectory level. All segments of a sampled trajectory stay together. The variants have equal trajectory counts and can cover different tasks.

Each archive includes `conversations.jsonl.zst`, `train.parquet` and `manifest.json`. The manifest records the sampling seed, split release and index hash. Individual trajectories retain their original collection revisions.

The older 3,000-trajectory release uses a different split. Keep it separate from this evaluation.
