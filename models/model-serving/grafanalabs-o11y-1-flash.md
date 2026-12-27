---
name: "O11y-1 Flash"
genre: "model-serving"
url: "https://huggingface.co/grafanalabs/o11y-1-flash"
model: "grafanalabs/o11y-1-flash"
license: "apache-2.0"
downloads: 887
likes: 47
created: "2026-12-06"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "評価スコアは配布者が記載した3試行の結果で、比較対象と推論プロバイダー・サービング設定が異なる比較を含む。一般的な優位性や再現性を示す独立検証ではない。必要なVRAM量や推論コストはモデルカードに明記されていない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2131895387321725357"]
fetched_at: "2026-12-27T08:21:59.528925+00:00"
---

# O11y-1 Flash

## 出来ること

- Grafanaのダッシュボード作成・変更、クエリ作成、メトリクス・ログ・トレースを横断したインシデント調査など、観測性エージェントでの利用を想定した27Bの視覚言語モデル。Grafana MCP Serverなどのツールをエージェント環境から利用する設計。モデル自身の出力には誤ったクエリや根拠のない推論があり得るため、ツール引数や変更操作は周辺システムで検証・認可する必要がある。

## 目的・背景

- Grafana Labsのモデルカードによると、Qwen3.8-27Bを基に、合成された観測性エージェントの作業例でLoRA追加学習したモデル。ダッシュボードやテレメトリーを扱う複数ステップのワークフローを支援する目的。カード記載のo11y-bench 1.1結果は配布者が報告した評価であり、推論プロバイダーや設定差を含む比較もある。結果は独立した再現確認や一般的な性能保証ではない。

## 収録ファイル

- BF16チェックポイント。モデルカード記載は27Bパラメーター、視覚言語 conditional generation、Apache License 2.0。

## 実行条件

- モデルカードはvLLM 0.33.0での設定例として、Qwen3 reasoning parser、tool-call parser、speculative decoding、最大コンテキスト長262144などを提示。Hugging FaceページにはTransformers、vLLM、SGLang、Docker Model Runnerの利用例もある。必要VRAM量、最小GPU要件、実行コストは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`vllm serve grafanalabs/o11y-1-flash --reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_xml --speculative-config '{"method":"qwen3_next_mtp","num_speculative_tokens":3}' --max-model-len 262144 --enable-prefix-caching` でサービングする。Grafana連携では別途Grafana MCP Serverとエージェントランタイムの設定が必要。実行時は狭い権限のサービスアカウントを使い、書き込み操作を周辺システムで認可・レビューするようモデルカードが案内している。

## 変更履歴

- 2026-12-27: 初回登録
