# LLM-FV SFT dataset transfer

Temporary transfer repository for three 256k-context variants of the LLM-FV SFT datasets.

| Archive | Variant | Trajectories |
|---|---|---:|
| `rs-original-256k.tar` | Rejection sampling, original reasoning | 3,032 |
| `rs-reviewed-256k.tar` | Rejection sampling, summarized and reviewed reasoning | 3,643 |
| `no-rs-original-256k.tar` | No rejection sampling, original reasoning | 3,334 |

Each archive contains `train.parquet`, `conversations.jsonl.zst`, and `manifest.json` in a directory named after the variant. The release also includes the SHA-256 checksums for all three archives.

[Download the datasets](https://github.com/3rdn4Li/llmfv-sft-transfer-20261208/releases/tag/data-20261208)
