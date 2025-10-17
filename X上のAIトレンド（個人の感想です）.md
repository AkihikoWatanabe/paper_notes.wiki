**個人がXを観測した範囲での感想なので、間違いなく抜けや見落としがあります。ご容赦ください!! 更新も不定期です!!**

# LLMs
## Pretraining
- 2025.09
  - Reinforcement Learningを `事前学習に活用` する研究が多く出てきました
    - [[Dong+, arXiv'25, 2025.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/2031)
    - [[Li+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2968)
    - [[Hatamizadeh+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3054)

## {Post, Mid}Training
### Reinforcement Learning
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
- 2025.10
  - 様々なRLによるmid-training手法が提案されてきましたが、結局どれが一番良いのか？というのを分析する研究が出てきました
    - [[Khatri+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3282)

## Personalization
  - ユーザの多様なクエリに対してLLMが適切な応答を返せるような取り組みが増えてきたように感じます 
    - [[Li+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3273)
    - [[Khatri+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3273)
    - [[Dou+, arXiv'25, 2025.10]]()

## LLMAgent
- 2025.09
  - `Long-horizon task` に対して高い性能が出るようにする研究が増えてきた気がします

## Small Language Models
- 2025.09
  - Small Language Models (SLMs)において、`MambaやRNNをベースとしたモデル` が多く出てきました
    - [[Ren+, arXiv'25, Microsoft, 2025.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/2181)
    - [[Basant+, arXiv'25, NVIDIA, 2025.08]](https://github.com/AkihikoWatanabe/paper_notes/issues/2475)
    - [[LFM2, LiquidAI'25, ]](https://github.com/AkihikoWatanabe/paper_notes/issues/2999)
    - [[LFM2-8B-A1B, LiquidAI'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3155)
    - [[Jamba Reasoning 3B, AI21Labs'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/3180)
    - [[IBM Granite 4.0, IBM, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3072)
  - `特定のタスクに特化した Small Language Model` が増えてきました
    - [[Sedd-X-Instruct-7B, ByteDance-Seed, 2025.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/2252)
    - [[PLaMo Translate, 今城+, PFN, Jxiv'25, 2025.08]](https://github.com/AkihikoWatanabe/paper_notes/issues/2517)
    - [[Liquid Nanos, LiquidAI, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2998)
    - [[Qwen3-LiveTranslate, Qwen Team, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2948)
    - [[Hunyuan-MT-7B, Tencent, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2634)

## Architecture
### Attention
- 2025.09
  - Sparse Attentionの話が増えてきたように感じます

# VLMs
## Streaming
- 2025.10
  - ビデオストリームをリアルタイムなlatencyで理解できる枠組みが登場しました [[Xu+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3270)