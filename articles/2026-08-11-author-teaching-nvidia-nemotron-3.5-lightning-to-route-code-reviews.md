---
name: "Teaching NVIDIA Nemotron 3.5 Lightning to route code reviews"
genre: "eval"
url: "https://www.coderabbit.ai/blog/teaching-nvidia-nemotron-3-5-lightning-to-route-code-reviews"
published: "2026-08-11"
flags: ["unverified"]
risk_notes: "精度・コスト・学習時間などの数値は記事著者による報告で、独立検証は確認できない。著者自身も本番トラフィックでの継続負荷検証は次段階としている。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/NVIDIAAI/status/2125707678244892736"]
fetched_at: "2026-12-29T03:41:07.565430+00:00"
---

# Teaching NVIDIA Nemotron 3.5 Lightning to route code reviews

## テーマ

- CodeRabbitのコードレビューにおけるルーティング判断を対象に、NVIDIA Nemotron 3.5 Lightningを追加学習した実験記事。

## 著者の主張

- 著者は、公開リポジトリ由来の例から知識蒸留で教師データを作り、リポジトリ単位で学習・評価データを分割したと説明している。SFTではNeMo AutoModelとBasetenのH100 Training Jobsを使い、rank-8 LoRAを1 epoch学習。学習率3種を比べ、2e-4のチェックポイントを次段階に選んだ。続くRLVRではNeMo RLのGRPOを使い、910件のプロンプトで学習したという。凍結した1,000件の評価では、正解ルートとの一致率がGPTベースラインの75.8%からSFT後80.4%、SFT+RLVR後80.7%になり、Cohenのκは0.429、0.461、0.544と報告。記事はさらに、単一の80 GiB A100とvLLMでの推論設定、8並列時の出力速度、同一評価タスクでの推定推論費用比較を記載している。著者の費用試算では1,000件あたり2.34ドル対1.16ドル。

## 裏取り・注意点

- 上記の実験条件と数値は記事に記載された著者側の報告として扱う。記事によればRLVRによるルート一致率の差の信頼区間はゼロをまたいでおり、統計的に決定的な改善とはしていない。また、評価1,000件の完了は確認したが、継続負荷や本番トラフィックでの検証は次段階としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CodeRabbit公式ブログ記事（Henry Lau、Juan Pablo Flores）: https://www.coderabbit.ai/blog/teaching-nvidia-nemotron-3-5-lightning-to-route-code-reviews

## 変更履歴

- 2026-12-29: 初回登録
