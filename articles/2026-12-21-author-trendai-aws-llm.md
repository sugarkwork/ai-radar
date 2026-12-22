---
name: "TrendAIとAWSによるサイバーセキュリティLLMの学習・長文脈推論の最適化"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/cyber-security-llm-training-and-long-context-inference-at-trendai/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事の技術構成とレイテンシ結果はTrendAIとAWS FDEによる説明・報告であり、独立した再現確認はしていない。us-east-1の平均レイテンシ79%減は記事の本番トラフィックを用いたshadow pipeline比較の報告で、runs数は元構成1402、最適化構成1288。対象モデルの名称や完全な学習・配備手順、全評価条件は記事に記載されていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ranespire/status/2135194912316391695"]
fetched_at: "2026-12-22T04:02:02.699565+00:00"
---

# TrendAIとAWSによるサイバーセキュリティLLMの学習・長文脈推論の最適化

## テーマ

- TrendAIとAWS Forward Deployed Engineering（FDE）が、サイバーセキュリティ向け長文脈LLMの推論品質と配備性能を改善した事例。記事では、学習パイプラインと推論サービングの両方について手法と設定を紹介している。

## 著者の主張

- 記事によると、TrendAIは30B超のオープンソースモデルを基に、SageMaker Studio上のLLaMA-FactoryでSFTを行い、その後、Amazon EKS上でverl、Ray、vLLMを使った反復GRPOへ移行した。報酬は脅威ラベル、リスクスコア、根拠、ラベルとスコアの整合性を組み合わせた。推論ではEC2 G7e上のvLLM、TP=4、NVFP4重み量子化、FP8 KV cache、prefix caching、chunked prefill、max_num_batched_tokens=8192を使用したと説明する。TrendAIのshadow pipeline比較では、us-east-1の平均レイテンシが14.59秒から3.13秒へ79%減、P95が214.29秒から25.24秒へ88%減だったと報告している。記事は、代表的なトラフィックで性能とドメイン固有の出力品質を併せて評価するよう勧めている。

## 裏取り・注意点

- これはTrendAIとAWS FDEの共著記事に記載された構成・評価結果であり、独立実測として確認したものではない。記事には比較対象の実トラフィック件数、構成の概要、レイテンシ値が記載されている一方、対象モデル名、完全な学習データ・コード・配備手順、全評価条件は示されていない。79%減はus-east-1の平均値であり、eu-central-1では平均2.10秒から2.03秒への変化とされる。記事内の数値や推奨設定は、記載されたモデル・トラフィック・環境での著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS公式ブログ「Cyber security LLM training and long-context inference at TrendAI」。2026-12-21公開。https://aws.amazon.com/blogs/machine-learning/cyber-security-llm-training-and-long-context-inference-at-trendai/

## 変更履歴

- 2026-12-22: 初回登録
