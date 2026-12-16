![AI research library](https://img.shields.io/badge/AI_RESEARCH-30_volumes-9a6415?style=for-the-badge)

# Artificial intelligence · Research library

Thirty independent monographs on how models learn, how researchers study them and how training systems scale. The repository name describes the briefing style, not a university affiliation or endorsement.

[Volume index](../README.md#the-30-volumes) · [Read the PDFs](../pdfs) · [Python sources](../src) · [License](../LICENSE)

## Choose a reading path

| Question | Volumes in reading order |
|---|---|
| How does a transformer represent text? | 09 Embeddings → 07 Attention → 05 GPT architecture |
| How do models learn from feedback? | 16 Reinforcement learning → 06 RLHF → 02 Constitutional AI |
| What changes when training scales? | 03 Scaling laws → 17 GPU clusters → 19 Distillation |

## Rebuild the collection

From the root, in a Python virtual environment:

```sh
python3 -m pip install reportlab pillow pymupdf
python3 src/build_all.py
```

Output goes to `pdfs/`. The separate [image processor](../process_images.py) prepares assets for the series.

**Reading critically:** distinguish published evidence from interpretation. For a correction, cite the volume, page, disputed statement and the primary paper that supports the revision.
