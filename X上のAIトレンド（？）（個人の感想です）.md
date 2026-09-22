**個人がXを観測した範囲での感想なので、間違いなく抜けや見落としがあります。ご容赦ください!! 更新も不定期です!!**

# News
- 2026.09
  - チャットは生成できない代わりに、軽量で安価、高速なモデルでcontextを与えることで、contextに基づいて構造化出力や関数呼び出しを実施することに特化したAPIやモデルが話題となっています。人間の思考モードでいうところの、System 1 に相当するモデルと説明で比喩されています。BERTをFinetuningし特定タスクに特化したモデルが同じような謳い方をしているので注意。zero-shotで汎用的に利用できる点が差別化の点では重要と考えられる。
    - [Jev Reproductions Tracker, multimodalart, 2026.09](https://github.com/AkihikoWatanabe/paper_notes/issues/6608)
    - [decider-2b, Mapika, 2026.09](https://github.com/AkihikoWatanabe/paper_notes/issues/6602)
    - [Needle 3 Automation Foundation Model For Tiny Devices, Cactus, 2026.09](https://github.com/AkihikoWatanabe/paper_notes/issues/6596)
    - [Introducing System One Models & Jev, TypeSafe AI, 2026.09](https://github.com/AkihikoWatanabe/paper_notes/issues/6578)
    - これらモデルはSystemOneModelタグで管理します。[検索結果はこちら。](https://github.com/AkihikoWatanabe/paper_notes/issues?q=state%3Aopen%20label%3ASystemOneModel)
- 2026.08
  - 現在のLLMにおいて、人間のような創造性を発揮できないことが欠点として様々な研究で指摘されています。RSIの分野では今後解決すべき課題となるでしょう。
  - Embodied AIの基盤モデルにおいて、one-shotで新たなタスクをIn-Context Learning可能な事例が出てきたようです。
    - [GEN-1.5: Embodied Foundation Models are One-Shot Learners, Generalist, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6390)
    - [Introducing S1: In-Context Learning for Robotics, Skild AI, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6442)
  - 2026.05に続き、loop構造を持つtransformerアーキテクチャ/latent reasoningに関する研究が多く出版れています。
  - RSIの枠組みで学習データを合成し性能改善
    - [Recursive Synthesis for Long-Horizon Terminal Tasks, Zhongzhi Li+, arXiv'26, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6295)
    - [RSIBench-Data: Benchmarking Data-Centric Research for Recursive Self-Improvement, Fanqing Meng+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6215)
    - [Autodata: An agentic data scientist to create high quality synthetic data, Ilia Kulikov+, arXiv'26, 2026.06](https://github.com/AkihikoWatanabe/paper_notes/issues/5873)
  - Self-improving Agent Harness
    - [DeepSeek Harness, Deepseek AI, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6337)
      - DeepseekHarnessは直接self-improvingを謳っていませんが、pluggableなハーネスなので、おそらくすぐにself-improvingさせました、といった話が出てくると思われます。
    - [Harness-R1: Learning to Edit Executable Runtime Harnesses from Agent Failure Trajectories, Shuai Shao+, arXiv'26, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6262)
    - [Prime Agent: A self-improving RLM agent, Prime Intellect, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6282)
    - [Living-Harness Is an Interactive-Agent Evolver, Yuetian Du+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6230)
    - [Ouroboros: A Self-Developing Frontier Coding Agent with Reviewed Core Evolution, Anton Razzhigaev+, arXiv'26, 2026.08](https://github.com/AkihikoWatanabe/paper_notes/issues/6322)
    - [Rethinking the Evaluation of Harness Evolution for Agents, Yike Wang+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6065)
    - [Meta-Harness: End-to-End Optimization of Model Harnesses, Yoonho Lee+, arXiv'26, 2026.03](https://github.com/AkihikoWatanabe/paper_notes/issues/5059)
    - [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents, Jenny Zhang+, ICLR'26, 2025.05](https://github.com/AkihikoWatanabe/paper_notes/issues/2012)
  - Qwen3.8-Maxが、Vision Language Modelの様々なベンチマークにおいて、Fable5, GPT-5.6-Solを上回るスコアを公表しました。中国系のモデルでアメリカのFrontier Model群と比較して幅広いベンチマークでSoTAに立つのは初めてな気がします。
    - [[Qwen3.8-Max: A New Bar for Coding and Cowork, Qwen Team, 2026.08]](https://github.com/AkihikoWatanabe/paper_notes/issues/6257)
- 2026.07
  - 機械学習モデルや推論スタック最適化などのverifiableなタスクにおけるautoresearch (Recursive Self-Improvement (RSI) を含む) の加速
    - [Frontis-MA1: Training an AI4AI Model towards Recursive Self-Improvement in Machine Learning Engineering, Junlin Yang+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6241)
    - [RSIBench-Data: Benchmarking Data-Centric Research for Recursive Self-Improvement, Fanqing Meng+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6215)
    - [AREX: Towards a Recursively Self-Improving Agent for Deep Research, Shuqi Lu+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6209)
    - [AIDE²: The First Evidence of Recursive Self-Improvement, Waco Team, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6046)
    - [PostTrainBench: Can LLM Agents Automate LLM Post-Training?, Ben Rank+, arXiv'26, 2026.03](https://github.com/AkihikoWatanabe/paper_notes/issues/4887)
    - [autoresearch, karpathy, 2026.03](https://github.com/AkihikoWatanabe/paper_notes/issues/4861)
    - [[autoresearch, Scientific Discovery関連Issue検索結果]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3Aautoresearch%2CScientificDiscovery)
  - GRPOにおいて、応答全体に対する単一のスカラー報酬（Sparse Reward）では、応答が正解/不正解であった場合に、トークンすべてに一律で正解/不正解の学習シグナルが供給されます。しかし、応答が長い場合や long horizon の設定の場合、trajectoryを部分的に見ると良かった/悪かった行動があり、それらに対して応答全体の単一スカラー報酬に基づいたシグナルを供給すると、悪かった行動が増強・良かった行動が抑制され、結果的に学習が不安定になります。このようなgapを解決するために、turnやトークンなどのより細かい単位で学習シグナルを供給するか（Credit Assignment）に関する研究が増えていきました。
    - [credit-assignment-is-all-you-need, haotian, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6196)
    - [CoRT: Counterfactual Replay for Token-Level Rubric-Guided Policy Optimization, Bo-Wen Zhang+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6219)
    - [TRACE: Turn-level Reward Assignment via Credit Estimation for Long-Horizon Agents, Leitian Tao+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6133)
  - サイバーセキュリティ関連の話題とコードベースの脆弱性検知特化モデル
    - [Codex Security, OpenAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6211)
    - [MAI-Cyber-1-Flash, MAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6198)
    - [Introducing Antares: Highly Efficient Open Weight AI Models for Vulnerability Localization, Cisco Blogs, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6189)
    - [長時間稼働モデル時代の安全性とアラインメント, OpenAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6150)
    - [OpenAI and Hugging Face partner to address security incident during model evaluation, OpenAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6100)
    - [GPT‑Red: Unlocking Self-Improvement for Robustness, OpenAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6096)
    - [SingGuard-NSFA, inclusionAI, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6084)
    - [[セキュリティと言語モデルに関するIssue検索結果]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3ASecurity%20label%3ALanguageModel)
  - 動画を用いた事前学習（text-to-video generation, next latent-representation prediction等）が Vision/Robotics の基盤モデルの構築に有効
    - [Scaling Video Pretraining with Imagination Models, induction labs, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6181)
    - [Introducing FLUX-mimic: Scaling Video-Action Models for General Purpose Dexterity, mimic robotics, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6177)
    - [Motif-3-Beta, Motif-Technologies, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6188)
    - [Video Generation Models are General-Purpose Vision Learners, Letian Wang+, ECCV'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6083)
    - [Scalable Visual Pretraining for Language Intelligence, Yiming Zhang+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6080)
    - [Vision Pretraining for Dense Spatial Perception, Zelin Fu+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6036)
    - [[Videoに基づく事前学習関連Issue検索結果]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3AComputerVision%20label%3APretraining%20Video)
  - long-horizon / multi-turn な RL において OPD を適用し、密な報酬を得る研究
    - [TRACE: Turn-level Reward Assignment via Credit Estimation for Long-Horizon Agents, Leitian Tao+, arXiv'26, 2026.07](https://github.com/AkihikoWatanabe/paper_notes/issues/6133)
  - Kimi K3がリリースされ Artificial Analysis IndexでOpus 4.8を上回っただけでなく、いくつかのベンチマークではFable5超えを達成しているようです。少なくともベンチマーク上の評価でOpenWeightモデルがProprietaryモデルにここまで肉薄、あるいは上回ったのは驚きであり、（おそらく初めてなので）歴史的な出来事に感じます。
    - [[Kimi K3: Open Frontier Intelligence, Moonshot AI, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/6057)
  - On-Policy Self-Distillationによって、推論能力が劣化したり、OODに対する汎化性能の低下、破壊的忘却を誘発するなど、様々な限界に関する研究
    - [[Denser $\neq$ Better: Limits of On-Policy Self-Distillation for Continual Post-Training, Meng Wang+, arXiv'26, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/5994)
    - [[Purified OPSD: On-Policy Self-Distillation Without Losing How to Think, Zhanming Shen+, arXiv'26, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/5995)
    - [[Rethinking On-Policy Self-Distillation for Thinking Models, Simran Kaur+, arXiv'26, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/6029)
    - [[List of issues regarding On-Policy Self-Distillation]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3AOn-Policy%20and%20label%3ADistillation%20and%20label%3ASelfDistillation)
  - LLMの事前学習におけるデータの繰り返し利用のダイナミクスに関する研究。
    - [[Scaling Data-Constrained Language Models, Niklas Muennighoff+, NeurIPS'23]](https://github.com/AkihikoWatanabe/paper_notes/issues/1829)
    - [[InfoLaw: Information Scaling Laws for Large Language Models with Quality-Weighted Mixture Data and Repetition, Fengze Liu+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5432)
    - [[Prescriptive Scaling Laws for Data Constrained Training, Justin Lovelace+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5433)
    - [[Repetition Mismatch: Why Data Mixture Experiments Don't Scale and How to Fix Them, Kevin Zhou+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5773)
    - [[Internal Data Repetition Destroys Language Models, Jessica Chudnovsky+, arXiv'26, 2026.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/5984)
    - [[Train Smarter, Not Longer: Memorization-Guided Data Reuse for Efficient LLM Training, Jingwei Zuo+, arXiv'26, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/6034)
    - [[list of issues regarding DataRepetition]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3ADataRepetition)
  - On-Policy Distillationに関する効率化、多様性、安定性の向上に関する研究
  - マルチエージェントシステムにおける、エージェント間の協働に関する研究。たとえば、協働することがバイアスによって難しいことを示す研究や、協働することを学習するような研究がある。
    - [[Multi-Agent Teams Hold Experts Back, Aneesh Pappu+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/5917)
    - [[When Identity Skews Debate: Anonymization for Bias-Reduced Multi-Agent Reasoning, Hyeong Kyu Choi+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/5997)
    - [[Learning Multi-Agent Coordination via Sheaf-ADMM, Jeffrey Seely+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5932)
    - [[list of issues regarding Multi-Agent Systems]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3AAIAgents%20and%20label%3AMulti%20and%20label%3ALanguageModel)
- 2026.06
  - 動画生成モデルの内部表現を用いた線形プロービングから動画が物理的に正しいか（物理的な妥当性）を二値分類ができることが示され、動画生成モデルでも世界のダイナミクスを理解している可能性が示唆されました。
    - [[The Invisible Hand of Physics: When Video Diffusion Models Know More Than They Show, Parsa Esmati+, arXiv'26, 2026.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/5739)
    - [[Interpreting Physics in Video World Models, Sonia Joseph+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/5740)
  - 事前学習においてData-Constrainedな設定で効率的に学習データを再利用する研究
  - Transformerにshort convolutionsを導入することで性能を改善する研究・モデルが増えてきました。
    - QK projectionの後にconvを導入
      - [[Kimi K3: Open Frontier Intelligence, Moonshot AI, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/6057)
    - KV projectionの後 + 残差ストリーム合流前にconvを導入
      - [[Inkling: Our open-weights model, THINKING MACHINES, 2026.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/6049)
    - [[Dynamic Short Convolutions Improve Transformers, Oliver Sieberling+, arXiv'26, 2026.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/5696)
    - Liquid Foundation Models (LFM) でも short convolutions が利用されていた
      - [[LFM2-2.6B-Exp, LiquidAI, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/4072)
    - このアーキテクチャは NIPS'21 において提案されたものが関連していると考えられ、下記研究ではQKV projection の後にconvolutionを導入することで性能が改善することが報告されている。
      - [[Primer: Searching for Efficient Transformers for Language Modeling, David R. So+, NIPS'21, 2021.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/4577)
  - VLA/WorldActionModelのための事前学習
  - Proactiveにユーザの意図を考慮してタスクを遂行するAI Agentとそのためのベンチマーク
- 2026.05
  - Post-Training RL/Continual Learningにブレークスルーの可能性（?）
    - AI Agentsのon-policy RLによるPost-Trainingにおいて、従来はoutcome-basedなrewardを用いるのが主流でしたが、outcomeだけでなく、環境からのフィードバックをそのままポリシーが予測するようなcross-entropy lossを用いることで、ターミナル環境においてモデルがターミナルのダイナミクスを理解し、より高いin-distribution/out-of-distributionに対する予測性能を発揮することが示されました。
    - また、モデルが一度環境のダイナミクスを理解した後は、モデルが何らかのアクションを実行し、アクションに対する環境からのフィードバックを予測した結果を、環境からの実際の応答との間でcross-entropy lossを用いて学習するだけで、タスクの性能が向上することが示されました（ただし、このような学習を続けた結果継続的に学習が持続するかはまだ不明）。
    - これは世界からの応答そのものが何らかの学習のシグナルを含んでおり、世界そのもののダイナミクスをモデルに理解させ、モデル内部に暗黙的なメンタルモデル（世界モデル）を内包させ、未来を予測できるようにする研究の一種とも見ることができます。
    - 本研究は潜在的に環境からrichなフィードバックが存在し、モデルが環境のダイナミクスを学習できる場合は広く適用できる可能性が高く、大きなブレークスルーになる可能性があります。
    - 手法の適用方法も非常にシンプルで、実装上の変更は従来の実装において環境からの応答のcross-entropy lossにmaskをかけていたものを除外するだけで良く、追加の計算コストも（多くは）生じません（追加の勾配計算分は増えるかもですが）。今後モデルに環境のダイナミクスそのものを理解させcontinual-learningを実現するような方向性の研究が進展する可能性があります。
    - [[ECHO: Terminal Agents Learn World Models for Free, Dimitris Papailiopoulos+, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5540)
  - AI Safety（後ほど追記）
    - [[Safety Alignment Should Be Made More Than Just a Few Tokens Deep, Xiangyu Qi+, ICLR'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/1908)
    - [[Constitutional AI: Harmlessness from AI Feedback, Yuntao Bai+, arXiv'22]](https://github.com/AkihikoWatanabe/paper_notes/issues/2903)
    - [[Bayesian scaling laws for in-context learning, Aryaman Arora+, COLM'25, 2024.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3157)
    - [[Agentic Misalignment: How LLMs Could Be Insider Threats, Aengus Lynch+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3323)
    - [[Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!, Xiangyu Qi+, ICLR'24, 2023.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3424)
    - [[Open Technical Problems in Open-Weight AI Model Risk Management, Casper+, SSRN'25, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3657)
    - [[Natural Emergent Misalignment from Reward Hacking in Production RL, Monte MacDiarmid+, arXiv'25, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3779)
    - [[Training large language models on narrow tasks can lead to broad misalignment, Nature 649, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4198)
    - [[Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs, Jan Betley+, arXiv'25, 2025.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4203)
    - [[New ARENA material: 8 exercise sets on alignment science & interpretability, CallumMcDougall, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4772)
    - [[Here are the 2025 AI safety papers and posts I like the most, Fabien Roger, LW, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/5013)
    - [[Conditional misalignment: common interventions can hide emergent misalignment behind contextual triggers, Jan Dubiński+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5394)
    - [[Exploration Hacking: Can LLMs Learn to Resist RL Training?, Eyon Jang+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5457)
    - [[Natural Language Autoencoders: Turning Claude’s thoughts into text, Anthropic, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5458)
    - [[Teaching Claude why, Anthropic, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5477)
    - [[Negation Neglect: When models fail to learn negations in training, Harry Mayne+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5531)
    - [[AI Safety related issues]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Safety%22&page=1)
  - 推論能力向上のためにloop構造を持つtransformerアーキテクチャ(latent reasoning)に関する研究が加速し始めました。(long-contextを効率的に扱うことがmotivationとして強いSSM, LinearAttention系は除く)
    - [[Universal Transformers, Mostafa Dehghani+, ICLR'19]](https://github.com/AkihikoWatanabe/paper_notes/issues/2605)
    - [[Looped Transformers are Better at Learning Learning Algorithms, Liu Yang+, ICLR'24]](https://github.com/AkihikoWatanabe/paper_notes/issues/2611)
    - [[Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation, Sangmin Bae+, NeurIPS'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2241)
    - [[Less is More: Recursive Reasoning with Tiny Networks, Alexia Jolicoeur-Martineau, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3189)
    - [[Encode, Think, Decode: Scaling test-time reasoning with recursive latent thoughts, Yeskendir Koishekenov+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3269)
    - [[Recursive Language Models, Zhang+, MIT CSAIL, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3457)
    - [[Scaling Latent Reasoning via Looped Language Models, Rui-Jie Zhu+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3514)
    - [[Recursive Language Models: the paradigm of 2026, PRIME Intellect, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4114)
    - [[Parcae: Scaling Laws For Stable Looped Language Models, Hayden Prairie+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5227)
    - [[Hyperloop Transformers, Abbas Zeitoun+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5364)
    - [[How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models, Kristian Schwethelm+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5365)
    - [[The Recurrent Transformer: Greater Effective Depth and Efficient Decoding, Costin-Andrei Oncescu+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5375)
    - [[Recursive Multi-Agent Systems, Xiyuan Yang+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5415)
    - [[HRM-Text: Efficient Pretraining Beyond Scaling, Guan Wang+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5509)
    - [[Generative Recursive Reasoning, Junyeob Baek+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5518)
    - [[Equilibrium Reasoners: Learning Attractors Enables Scalable Reasoning, Benhao Huang+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5550)
    - [[list of latent reasoning issues]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20(label%3ARecursiveModels%20OR%20label%3ARecurrentModels)%20AND%20label%3ALatentReasoning)
  - LLMの重みを超球面上に配置するような制約を導入することで事前学習を安定化する技術に関する研究が注目されているように感じます。実際、[nanoGPT Speedrun](https://github.com/AkihikoWatanabe/paper_notes/issues/2223)において、重みをフロベニウスノルムによって正規化した上で最適化する (Hyperball Optimization) ことで、超球面上に配置されるように明示的に制約したOptimiserがSoTAを更新しています。
    - [[nGPT: Normalized Transformer with Representation Learning on the Hypersphere, Ilya Loshchilov+, ICLR'25, 2024.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/1465)
    - [[Fantastic Pretraining Optimizers and Where to Find Them 2.1: Hyperball Optimization, Wen+, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4261)
    - [[Demystifying Manifold Constraints in LLM Pre-training, Kang An+, arXiv'26, 2026.05]](https://github.com/AkihikoWatanabe/paper_notes/issues/5474)
  - 最先端のOpenWeight LLMにおいて、Multi-teacher On-Policy Distillation (MOPD)を用いることで、特定の能力に特化させると他の能力が劣化するLLM post-trainingにおけるジレンマを克服する動きが増えてきました。
    - [[Multi-Teacher On-Policy Distillation: A New Post-Training Primitive, Yumo Xu, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5427)
    - [[Introducing MiMo-V2-Flash, Xiaomi, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/3961)
    - [[GLM-5: from Vibe Coding to Agentic Engineering, GLM-5 Team+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4618)
    - [[Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation, Zhuolin Yang+, arXiv'26, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4945)
    - [[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence, DeepSeek-AI, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5316)
    - [[NVIDIA Nemotron 3 Ultra, nvidia, 2026.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/5687)
    - On-Policy (Self-)Distillationに関する解説や論文は以下
      - [[On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes, Rishabh Agarwal+, ICLR'24, 2023.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/3512)
      - [[Self-Distillation Enables Continual Learning, Idan Shenfeld+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4329)
      - [[Reinforcement Learning via Self-Distillation, Jonas Hübotter+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4336)
      - [[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models, Siyan Zhao+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4275)
      - [[On-Policy Distillation, Thinking Machines, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3471)
      - [[Understanding Self-Distillation and Privileged Information Distillation, Penaloza+, 2026]](https://github.com/AkihikoWatanabe/paper_notes/issues/5704)
      - [[OPSD Lecture by Sasha Rush]](https://x.com/srush_nlp/status/2062359839783657816?s=20)
- 2026.04
  - LLM ServingにおけるKV Cacheの量子化/圧縮に関する研究が増えてきました。
  - AI Agentの評価として、評価のために作られたSandbox (Environment)ではなく、実在する現実のプロダクション環境で評価する研究が増えてきました。Sandboxではうまくいくモデルも、現実に存在する環境になると苦戦するようです。
    - [[ClawBench: Can AI Agents Complete Everyday Online Tasks?, Yuxuan Zhang+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5201)
    - [[LinuxArena: A Control Setting for AI Agents in Live Production Software Environments, Tyler Tracy+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5280)
  - AI Agentがcontinual learningを実現する方法として、初期は実行時のtrajectoryをmemoryに蓄積し、実行時にmemory中のtrajectoryを検索して活用する方法が提案され、その後生のtrajectoryを活用する方法はcontextを無駄遣いするため生のtrajectoryをAgent Skillsに蒸留するアプローチが提案されてきたようですが、蒸留したAgent Skillsをモデルの内部パラメータに組み込むようなアプローチを提案する研究が出てきました。
    - [[SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning, Peng Xia+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4526)
    - [[SKILL0: In-Context Agentic Reinforcement Learning for Skill Internalization, Zhengxi Lu+, arXiv'26, 2026.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/5113)
- 2026.03
  - AI Agentにおけるlong horizonなタスクに対する処理能力向上が盛んに研究される中、trajectoryを生成したモデル自身が、生成したtrajectoryを要約することでcontextを圧縮する技術が登場し、CursorのComposer 2で活用されました。
    - [[より長いホライズンに向けた Composer の学習, Cursor, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4958)
    - [[Reasoning Cache: Continual Improvement Over Long Horizons via Short-Horizon RL, Ian Wu+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4439)
    - [[InftyThink+: Effective and Efficient Infinite-Horizon Reasoning via Reinforcement Learning, Yuchen Yan+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4484)
  - World Models, EmbodiedAI研究の加速を受け、基盤となるデータセットの不足を改善するため、大規模な動画データセットの公開が増えてきました。
    - [[xperience-10m, ropedia-ai, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4922)
    - [[computer-use-large, markov-ai, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4908)
    - [[Solaris: Building a Multiplayer Video World Model in Minecraft, Georgy Savva+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4910)
    - [[A Very Big Video Reasoning Suite, Maijunxian Wang+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4709)
    - [[action100m-preview, Meta, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4217)
    - [[EgoEdit: Dataset, Real-Time Streaming Model, and Benchmark for Egocentric Video Editing, Runjia Li+, arXiv'25, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/4916)
  - World Modelsを研究開発するためのスタートアップが増えてきました。アカデミアの方が主体(?)となっているケースが多いように感じます。
    - [[The Simulation Company, Simile, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4552)
      - 2024年頃設立され、2026年3月に大型資金調達?
    - [[Interactive Intelligence from Human Xperience, Ropedia, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/3974)
      - 2025年12月頃（に大型資金調達）?
    - [[Towards Efficient World Models, Moonlake, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4827)
      - 2025年10月頃（に大型資金調達）?
  - 与えられた計算コストやモデルサイズの元、効果的なDataMixtureを効率的に推定する研究が増えてきたように感じます。古くからはルールベースやStrong LLMによってData Filteringを事前に実施し学習、その後個々の学習データを学習データに加えた時の効用（influence score）を推定しデータを選択するような方法が提案されてきたようですが、これらの手法は多様性に乏しく、計算コストが高いということで、より計算効率が高く学習に寄与するDataを事前に、あるいは学習中に動的に選択する方法が模索されているようです。
    - [[Capacity-Aware Mixture Law Enables Efficient LLM Data Optimization, Jingwei Li+, arXiv'26, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4873)
    - [[Aioli: A Unified Optimization Framework for Language Model Data Mixing, Mayee F. Chen+, ICLR'25, 2024.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/4254)
    - [[Adaptive Data Optimization: Dynamic Sample Selection with Scaling Laws, Yiding Jiang+, ICLR'25, 2024.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/4255)
    - [[Harnessing Diversity for Important Data Selection in Pretraining Large Language Models, Chi Zhang+, ICLR'25 Spotlight, 2024.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/4257)
    - [[Rho-1: Not All Tokens Are What You Need, Zhenghao Lin+, NeurIPS'24, 2024.04]](https://github.com/AkihikoWatanabe/paper_notes/issues/4925)
  - AI Agentの推論時において、デフォルトで全ての会話にContextとして付与される`AGENTS.md`に関して、その効果の分析や評価を実施する研究が出てきました。
    - [[On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents, Jai Lal Lulla+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4775)
    - [[Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?, Thibaud Gloaguen+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4710)
    - [[Context Engineering for AI Agents in Open-Source Software, Seyedmoein Mohsenimofidi+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/4769)
  - 事前学習段階でマルチモーダルな情報を活用することで、モダリティ間の交互作用によるgainを得る手法や世界モデルを目指す研究が増えてきました。
    - [[NEO-unify: Building Native Multimodal Unified Models End to End, SenseTime, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4804)
    - [[Beyond Language Modeling: An Exploration of Multimodal Pretraining, Shengbang Tong+, arXiv'26, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4786)
    - [[Qwen3.5: Towards Native Multimodal Agents, Qwen Team, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4584)
    - [[The Second Pre-training Paradigm, Jim Fan, X, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4415)
    - [[World Action Models are Zero-shot Policies, Seonghyeon Ye+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4429)
    - [[Kimi K2.5: Visual Agentic Intelligence, Kimi Team+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4316)
    - [[ERNIE 5.0 Technical Report, Haifeng Wang+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4449)
    - [[STEP3-VL-10B Technical Report, Ailin Huang+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4235)
    - [[TUNA: Taming Unified Visual Representations for Native Unified Multimodal Models, Zhiheng Liu+, arXiv'25, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/3870)
    - [[Next-Embedding Prediction Makes Strong Vision Learners, Sihan Xu+, arXiv'25, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/4012)
    - [[Ming-Omni: A Unified Multimodal Model for Perception and Generation, Inclusion AI+, arXiv'25, 2025.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/2300)
  - プライバシーに配慮したLLM/AI Agentsクライアントを構築、利用する動きが見受けられます。
    - [[agent-vault, botiverse, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4766)
    - [[The Open Anonymity Project, The Open Anonymity Project, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4766)
  - プライバシーに配慮した学習手法も提案されてきています。差分プライバシーの考え方を用いた学習手法や、データオーナー側がAdapter Weightを学習し提供するような手法が提案されているようです。
    - [[DP-RFT: Learning to Generate Synthetic Text via Differentially Private Reinforcement Fine-Tuning, Fangyuan Xu+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4513)
    - [[ENGRAM, EvolvingLMMs-Lab, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4513)
    - [[FlexOlmo: Open Language Models for Flexible Data Use, Weijia Shi+, NeurIPS'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2186)
    - [[Scaling Laws for Differentially Private Language Models, Ryan McKenna+, ICML'25, 2025.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/2791)
- 2026.02
  - AI Agentをより多様、かつlong-horizon（長期の思考家庭）が必要なタスクに汎化させるために、RLのためのtrajectoryデータを自動的に生成、あるいはAI Agentがタスクに取り組みoutcomeを評価するため環境（Environment）を構築する研究が盛んになってきました。
    - ここで言う環境とは、多くの場合Docker Containerのような仮想環境であり、Containerの中にはAI Agentが利用可能なツール群の定義や、実施するタスクのInstruction、タスクのoutcomeの正誤を判定するためのVerificationなどの仕組みが備わっています。
    - `Environment` タグが付与された[Issue](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3AEnvironment)をご参照ください。
  - AI Agentのlong horizonタスクに対する性能を向上させるために、タスクをサブタスクに分解し（場合によっては異なるエージェントに）実行させ、結果を圧縮してContextとして加える操作を繰り返すことで、Contextをマネジメントしながら並列で複雑なタスクを遂行するRLに基づいた手法が提案され、Kimi K2.5で活用されました。
    - [[Scaling Long-Horizon LLM Agent via Context-Folding, Weiwei Sun+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3305)
    - [[Kimi K2.5: Visual Agentic Intelligence, Kimi Team+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4316)
  - 2026年2月時点で、オリジナルのLoRAが提案されてから約50種類以上の変種が提案されてきましたが、コーディング・数学ドメインにおいて、さまざまなモデルスケール・バッチサイズ・学習率で広範な追試を実施し代表的な手法を再評価したところ、学習率を適切に調整したLoRAが依然として後続のモデルと同等以上に到達することが実験的に示されました。これを受けて、後続の手法は比較の際にハイパーパラメータの調整が不十分であることが指摘されています。
    - [[Learning Rate Matters: Vanilla LoRA May Suffice for LLM Fine-tuning, Yu-Ang Lee+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4483)
    - [[LoRA: Low-Rank Adaptation of Large Language Models, Edward J. Hu+, ICLR'22]](https://github.com/AkihikoWatanabe/paper_notes/issues/1956)
  - Agentの能力を独自に定義した指示やcontext, ツールで拡張するパッケージである `Agent Skills` に関して、実際のdownstreamタスクに与える影響を分析するための初めてのベンチマークがリリースされました。得られたtakeawayについては下記文献のIssueをご参照ください。
    - [[SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks, Xiangyi Li+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4591)
  - 事前学習とSFT（Finetuning）後のdownstreamタスク性能の関係性について調査する研究が増えてきました。
    - 事前学習中にweight decayを実施しないWarmup-Stable-Only (WSO) Schedulerを用いると、事前学習終了時点でのlossは劣化するが、SFT後のdownstreamタスクの性能は高くなる
      - [[Pre-training LLM without Learning Rate Decay Enhances Supervised Fine-Tuning, Kazuki Yano+, arXiv'26, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/4962)
    - Diffusion Language Models において、Perplexityが事前学習では低かったものがSFT後のDownstreamTaskにおいて他のモデルを上回る現象
      - [[Scaling Beyond Masked Diffusion Language Models, Subham Sekhar Sahoo+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4604)
    - Pretraining Weight Decay を大きくするとPerplexityは悪化するが、SFTを通じて最終的に得られるdownstream taskの性能のgainは増える
      - [[Weight Decay Improves Language Model Plasticity, Tessa Han+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4537)
    - [[事前学習とSFTのdownstream taskの関連性に関する研究のリスト]](https://github.com/AkihikoWatanabe/paper_notes/issues?q=is%3Aissue%20state%3Aopen%20label%3APretraining%20label%3A%22Supervised-FineTuning%20(SFT)%22%20and%20label%3ADownstreamTasks)
  - 物理学・数学・コンピュータサイエンスにおけるScientific Discoveryに関する研究においていくつかの動きがありました（後ほど追記）。
    - First Proof
    - Gemini DeepThink
    - GPT-5.2
    - ...
- 2026.01
  - Test-time Scalingの性能が向上するようにRLでpost-trainingする方向性の研究が増えてきたように感じます。
    - [[PaCoRe: Learning to Scale Test-Time Compute with Parallel Coordinated Reasoning, Jingcheng Hu+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4236)
      - モデルが複数のReasoning traceを生成し、それぞれに対してCompaction Functionを適用しtraceを圧縮してCompaction Message Mを形成。prompt xに対して追加でMを付与して同様の処理を繰り返すことでcontext windowの制約を超えたresoning能力を獲得する手法（Parallel/Sequential test-time scalingの良い所どりをしている）
    - [[Multiplex Thinking: Reasoning via Token-wise Branch-and-Merge, Yao Tang+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4240)
      - reasoning traceの各生成stepにおいて、discreteなtokenではなく、continuous vectorによるk個のsoft-tokenを生成することで多様な思考過程を同時に表現し、最終的にsoft-tokenを集約し応答を得るような手法で、parallel/sequential test-time scalingの双方に効果があることを示した研究
    - [[Think Longer to Explore Deeper: Learn to Explore In-Context via Length-Incentivized Reinforcement Learning, Futing Wang+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4562)
      - ポリシーが正解できなかった場合に"いつもより少しだけ長く考える"ことを奨励し、かつ特定の思考のstateに頻繁に訪れた場合にペナルティを与えるような報酬設計によって、思考過程の多様性と必要に応じて長く思考する挙動を身に着けさせることで、Sequentialなtest-time-scalingの性能をRLによって改善する手法 
    - [[ParaGator: Learning to Aggregate through Online RL, Li+, 2026.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/5058)
  - Self-Distillationに基づくRLに関する研究が同時期に多く出てきました。
    - [[Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models, Siyan Zhao+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4275)
    - [[Self-Distillation Enables Continual Learning, Idan Shenfeld+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4329)
    - [[Reinforcement Learning via Self-Distillation, Jonas Hübotter+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4336)
    - [[Expanding the Capabilities of Reinforcement Learning via Text Feedback, Yuda Song+, arXiv'26, 2026.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4412)
  - World Modelsに関する研究が加速してきたように感じます。
  - LLMをよりスパースにするための新たな方向性としてEmbeddingが模索され始めました。要は「学習済みの記憶はTransformer内部の演算で毎回処理するのではなく、外部モジュールに置いておいて軽量な方法でlookupした方が安価でパラメータも効率的」という考え方のようです。
    - [[Scaling Embedding Layers in Language Models, Da Yu+, NeurIPS'25, 2025.02]](https://github.com/AkihikoWatanabe/paper_notes/issues/4366)
    - [[Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models, Xin Cheng+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4183)
    - [[STEM: Scaling Transformers with Embedding Modules, Ranajoy Sadhukhan+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4228)
    - [[Scaling Embedding Outperforms Scaling Experts in Language Models, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4334)
    - [[L$^3$: Large Lookup Layers, Albert Tseng+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4352)
    - [[MemoryLLM: Plug-n-Play Interpretable Feed-Forward Memory for Transformers, Ajay Jaiswal+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4381)
    - [[JTok: On Token Embedding as another Axis of Scaling Law via Joint Token Self-modulation, Yebin Yang+, arXiv'26, 2026.01]](https://github.com/AkihikoWatanabe/paper_notes/issues/4383)
- 2026.12
  - Transformerアーキテクチャの改善をする研究が増えてきたように感じます。
  - VLMのSpatialUnderstandingに関する課題に注意が向けられるようになり、アーキテクチャの改善やベンチマークが増えてきたように感じます。
  - VLAに関するスケーリング則が見出され、Roboticsに関する大規模なデータを収集できる環境を整備する動きが見られます。
  - 動くオブジェクト(Dynamic Object)に関するデータセットとベンチマークが公開され、現状のVLAの動的なオブジェクトに対するManipulationの限界が示されました。
    - https://github.com/AkihikoWatanabe/paper_notes/issues/4356
- 2025.11
  - （後で書く）
    - [[DR Tulu: An open, end-to-end training recipe for long-form deep research, AI2, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3722)
  - （後で書く）
    - [[From shortcuts to sabotage: natural emergent misalignment from reward hacking, Anthropic, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3779)
  - （後で書く）
    - [[Introducing SAM 3D: Powerful 3D Reconstruction for Physical World Images, Meta, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3755)
  - （後で書く）
    - [[Olmo 3: Charting a path through the model flow to lead open-source AI, Ai2, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3766)
  - Kimi K2 Thinkingが公開され、codingやsoftware engineering系のベンチマークではGPT-5(high)やClaude Sonnet 4.5 (thinking) にやや劣るものの、深い推論や学術的な知識が求められるHumanity Last Exam, 高度なブラウジング能力が求められるBrowseCompなどのベンチマークで上回りました。
    - [[Humanity's Last Exam, Long Phan+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/1730)
    - [[BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents, Jason Wei+, arXiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2451)
    - [[Introducing Kimi K2 Thinking, MoonshotAI, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3611)
  - Gemini 3 Proが発表され、多くのベンチマークでGPT-5.1を上回る性能を示しました。ベンチマークのスコアでここまで広範な範囲でGPTが追い抜かれるのは初めてな気がしており、一つの転換点のように感じます。nano banana proのベンチマーク上のスコアもgpt-imageを凌駕しており、LLM/VLM/画像生成などの分野でGoogleがベンチマーク上ではトップランナーになったように見えます。
    - [[Gemini 3 による知性の新時代, Google, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3725)
    - [[Introducing Nano Banana Pro, Google, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3774)
  - (後で書く)
    - [[DeepSeek-Math-V2, DeepSeekAI, 2025.11]](https://github.com/AkihikoWatanabe/paper_notes/issues/3827)
  - Contrastive RLという設定において、ネットワークの層を深くしていくことで時点から性能が大きく改善し始めるいわゆる創発現象が観測されたようです。
    - [[Wang+, NeurIPS'25 Best Paper Awards]](https://github.com/AkihikoWatanabe/paper_notes/issues/3859)
- 2025.12
  - DeepSeek-V3.2が公開され、数学やtooluseベンチマークにおいてGPT-5(high)と同等かそれ以上の性能を示しました。tooluseでは依然としてClaude 4.5 Sonnet, Gemini 3 Proよりもベンチマークスコア上では少し劣っているのと、GPT-5.1と比較がされていないのでなんとも言えないですが、Proprietary Modelに対してOpenWeightモデルがさらに性能で近づいたように見えます。
    - [[DeepSeek-AI, 2025.12]](https://github.com/AkihikoWatanabe/paper_notes/issues/3860)
# LLMs
## Pretraining
- 2025.09
  - Reinforcement Learningを `事前学習に活用` する研究が多く出てきました
    - [[Dong+, arXiv'25, 2025.07]](https://github.com/AkihikoWatanabe/paper_notes/issues/2031)
    - [[Li+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/2968)
    - [[Hatamizadeh+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3054)
- 2025.10
  - （おそらく事前学習データ枯渇, 事後学習の計算リソースの増大を受けて）transformerのアーキテクチャや事前学習の目的関数を改良する研究が増えてきたように感じます
    - [[Shao+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3559)
      - AutoEncoderでKトークンを潜在ベクトルzに圧縮しzをAutoregressiveModelで予測する
    - [[Jie Zhu+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3514)
      - decoder-only transformerに再帰ループを入れる（いわゆる [Looped Transformer, Liu Yang+, ICLR'24](https://github.com/AkihikoWatanabe/paper_notes/issues/2611)）
    - [[Divyat Mahajan+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3299)
      - 逆方向言語モデルを学習しそのhidden stateを教師信号とし（順方向言語モデルの別ヘッドを通じて得られたhidden stateと）L2 lossで学習する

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
    - [[Koishekenov+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3269)
    - [[Alexia Jolicoeur-Martineau, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3189)
    - [[Kang+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3313)
    - [[Ye+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3314)
- 2025.10
  - 様々なRLによるmid-training手法が提案されてきましたが、結局どれが一番良いのか？というのを分析し、Scaling Lawsを導く研究が出ました
    - [[Khatri+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3282)
  - `Reasoningのトークン効率をあげる`話が増えてきた気がします
    - [[Aghajohari+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3191)
    - （後で追記）
  - RLにおいて `エントロピーを制御`　することで安定性を向上させましょうという研究が増えてきた気がします
  - RLの学習-推論のミスマッチによって学習が不安定・非効率になる（=オンポリシーの手法なのにオフポリシー気味に学習していることになる）問題がRL学習時にFP16を利用するだけで（アルゴリズムの枠を超えて）改善することが示されたようです
    - [[Penghui Qi+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3532)
    - RLにおける学習-推論のミスマッチはこちらのブログにまとまっています [Yao+, 2025.08](https://github.com/AkihikoWatanabe/paper_notes/issues/2552)

## Evaluation
### Real-World Tasks
- 2025.10
  - LLMの性能が実世界の実務タスクで評価されており、（個々のベンチマークでは分かりづらい）AIの指数関数的な成長が続いていることが明らかになっています
    - [[Measuring AI Ability to Complete Long Tasks, METR, 2025.03]](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/), [[Kwa+, arXiv'25, 2025.03]](https://github.com/AkihikoWatanabe/paper_notes/issues/1842)
      - METRブログは継続的に更新が続いているので、今後もwatchすると良いかもしれません
    - [[Patwardhan+, OpenAI, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3027), [[Patwardhan+, arXiv'25, OpenAI, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3187)

### User-focused Generation / Evaluation
- 2025.10
  - ユーザの多様なinputに対してLLMが適切な応答を返せる/評価できるような取り組みが増えてきたように感じます 
    - [[Li+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3082)
    - [[Dou+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3273)
    - [[Okite+, EMNLP'25 Findings, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3018)
    - [[Sorensen+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3247)

## SSMs
- 2025.10
  - Mamba3がopenreviewに投稿されました [[Mamba3, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3246)

## Coding
- 2025.10
  - User Preferenceを考慮した生成/評価をしたいね、という話がでてきたように感じます
    - [[Zhuo+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3242)
  
## LLMAgent
- 2025.09
  - （合成データを作成することで） `Long-horizon task` に対して高い性能が出るようにする研究が増えてきた気がします
    - [[Motwani+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3190)

## Test Time Scaling
- 2025.10
  - Parallel Scalingにおいて多様性を高めることで効率を高めようという研究が増えてきた気がします

## Test Time Learning
- 2025.10
  - 外部メモリに過去の経験を蓄積することでモデルの内部パラメータを更新せずに性能を向上させる `Test Time Learning` という（新しい？）パラダイムが登場しました
    - [[Ouyang+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3041)
      - `Test Time Learning`という呼称は本研究で提唱されているように感じます
    - [[Ho+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3236)
    - [[Cai+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3290)

### Memory
- 2025.10
  - メモリをうまく扱おうという話が増えてきたように感じます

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

### Model
- 2025.10
  - Recursiveなアーキテクチャを扱う話が増えてきたように感じます
    - [[Koishekenov+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3269)
    - [[Alexia Jolicoeur-Martineau, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3189)
    - [[Zhang+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3285)

### Diffusion Model
- 2025.10
  - dLLMにおいて高速なinferenceが可能な（初めての？）OpenSourceフレームワークが登場しました [[Ma+, arXiv'25, inclusionAI 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3248)

# VLMs
## training
- 2025.10
  - 画像-テキストのペアデータではなく、ラベル無しデータでスケールな学習を実施する手法が増えてきた気がします
    - [[Wang+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3241)
    - 

## Streaming
- 2025.10
  - ビデオストリームをリアルタイムなlatencyで理解できる枠組みが登場しました [[Xu+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3270)

## Vision Encoder/Decoders
- 2025.10
  - ViTに基づくVisionEncoder/Decoderが登場しました [[Zheng+, arXiv'25, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3258)

# VDMs
- 2025.06
  - Self-Forcing と呼ばれる学習-推論時のcontextのgapを埋める学習方法により動画生成のConsistencyが向上したようです [[Huang+, NeurIPS'25, 2025.06]](https://github.com/AkihikoWatanabe/paper_notes/issues/2870)
- 2025.09
  - H100 1基でリアルタイム（ストリーミング形式）で長編動画（240秒程度）の動画をインタラクティブに生成することができるようになったようです [[デモ]](https://nvlabs.github.io/LongLive/) [[Yang+, arXiv'25, 2025.09]](https://github.com/AkihikoWatanabe/paper_notes/issues/3291)
    - インタラクティブというのは、すなわち「動画のストリーミングの途中で、テキストで追加の指示を出して生成される内容を変えられる」という意味です

# Applications
- 2025.10
  - `特定のドメインに特化したLLM` を用いたサービス展開が基盤モデルを開発する企業の間で増えてきたように感じます（元々あるとは思いますが）
    - [[Advancing Claude for Financial Services, Anthropic, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3473)
    - [[PLaMo翻訳, PFN, 2025.09]](https://www.preferred.jp/ja/news/pr20250930/) [[PLaMo Translate: 翻訳特化大規模言語モデルの開発, ,今城+, PFN,  Jxiv'25]](https://github.com/AkihikoWatanabe/paper_notes/issues/2517)
    - [[How we are building the personal health coach, Patel+, Google, 2025.10]](https://github.com/AkihikoWatanabe/paper_notes/issues/3483)