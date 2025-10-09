# LLMs
## Pretraining
- 2025.09
  - Reinforcement Learningを事前学習に活用する研究が出てきました
    - [[Dong+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2031)
    - [[Li+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2968)
    - [[Hatamizadeh+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/3054)
  - Small Language Models (SLMs)において、MambaやRNNをベースとしたモデルなどのKV Cacheに依存しないモデルがたくさん出てきました
    - [[LFM2, LiquidAI'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2999)
    - [[Jamba Reasoning 3B, AI21Labs'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/3180)
## {Post/Mid}Training
- 2025.09
  - RLにおいて、ロールアウトに利用するサンプルの難易度を調整することでサンプル効率を向上させる研究が増えてきた気がします
    - サンプル効率を上げるだけではなく上界を突破する、といった話も見受けられる気がします

## Architecture
### Attention
- 2025.09
  - Sparse Attentionの話が増えてきたように感じます