# LLM-FV SFT dataset transfer

Three LLM-FV SFT datasets with 3,000 trajectories each and a 256k context limit.

| Archive | Settings | Trajectories |
|---|---|---:|
| `rs-original-256k.tar` | Rejection sampling, original reasoning | 3,000 |
| `rs-reviewed-256k.tar` | Rejection sampling, summarized and reviewed reasoning | 3,000 |
| `no-rs-original-256k.tar` | No rejection sampling, original reasoning | 3,000 |

Each dataset was sampled independently and uniformly without replacement from its source. The sampling seed is recorded in its manifest. Each archive contains `train.parquet`, `conversations.jsonl.zst`, and `manifest.json`.

[Download the datasets and SHA-256 checksums](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261208-3000)
