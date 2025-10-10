# LLMs
## Pretraining
- 2025.09
  - Reinforcement Learningを `事前学習に活用` する研究が多く出てきました
    - [[Dong+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2031)
    - [[Li+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2968)
    - [[Hatamizadeh+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/3054)
  - Small Language Models (SLMs)において、`MambaやRNNをベースとしたモデル` が多く出てきました
    - [[LFM2, LiquidAI'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2999)
    - [[Jamba Reasoning 3B, AI21Labs'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/3180)
## {Post/Mid}Training
- 2025.09
  - RLにおいて、ロールアウトに利用する `サンプルの難易度を調整` することでサンプル効率を向上させる研究が増えてきた気がします
    - サンプル効率を上げるだけではなく上界を突破する、といった話も見受けられる気がします
  - Discreteな空間（トークン列）でReasoningさせるのではなく、Continuousな空間（Embedding Space）でReasoningさせる `Latent Reasoning` 系の話が増えてきたように感じます
    - [[Hao+, COLM'25, 2024.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/1586)
    - [[Geiping+, arXiv'25. 2025.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/1753)
    - Survey Paper: [[Zhu+, arXiv'25, 2025.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/2176)
    - [[Butt+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2961)
    - [[Wei+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3031)
    - [[Liu+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3091)

## Architecture
### Attention
- 2025.09
  - Sparse Attentionの話が増えてきたように感じます