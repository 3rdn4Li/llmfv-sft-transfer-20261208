# LLM-FV SFT dataset transfer

[Download the 2,500-trajectory archives without documentation-generated tasks](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261218-2500-no-docs)

| Archive | Reasoning | Rejection sampling | Trajectories | Replaced | Unique training tasks | Parquet rows |
|---|---|---|---:|---:|---:|---:|
| `rs-original-256k.tar` | Original | Yes | 2,500 | 14 | 1,453 | 2,511 |
| `rs-reviewed-256k.tar` | Summarized and reviewed | Yes | 2,500 | 24 | 1,463 | 2,518 |
| `no-rs-original-256k.tar` | Original | No | 2,500 | 24 | 1,522 | 2,510 |

The training split comes from `llm-fv/llm-fv-formal-repos/data/tasks.jsonl` at Gitea tag `release-82b822c81603de51c23b1a2a23e1bc6280c2752d`. LeanCIL, SampCert and Lean-Yjs remain held out. Of the 2,567 training tasks in ProofGen and Code+ProofGen, 133 with an `instance.target_revision` beginning with `documented-proofgen-` are excluded. This leaves 2,434 eligible training tasks. The 583 evaluation tasks are unchanged. SpecGen is excluded.

Each variant keeps every eligible trajectory from the original 2,500-trajectory draw. Replacements were sampled uniformly without replacement from the remaining eligible trajectories in the same full 256K source variant. Across the three archives, 1,614 distinct tasks appear in at least one variant and 1,356 appear in all three.

Each archive includes `conversations.jsonl.zst`, `train.parquet` and `manifest.json`. The manifest records the sampling seed, exclusion, replacement count, split release and index hash. Multiple Parquet segments can belong to one trajectory. Count distinct `sample_id` values to recover the trajectory count.

The original 3,000-trajectory release uses a different split. Keep it separate from this evaluation.
