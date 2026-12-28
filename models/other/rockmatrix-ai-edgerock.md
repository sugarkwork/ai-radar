---
name: "EdgeRock-4B"
genre: "other"
url: "https://huggingface.co/rockmatrix-ai/EdgeRock"
model: "rockmatrix-ai/EdgeRock"
license: "other"
downloads: 362
likes: 29
created: "2026-10-07"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "性能・ベンチマーク値は作者の報告であり、独立した再現確認はしていない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137373023816868132"]
fetched_at: "2026-12-28T13:15:21Z"
---

# EdgeRock-4B

## 出来ること

- テキストと画像を入力し、推論・コーディング・エージェント作業向けのテキストを生成する4Bモデル。公式モデルカードは、再帰状態、ローカル注意、Rock Memory Anchors (RMA) を組み合わせ、履歴容量を固定する設計を説明している。性能値は作者による報告。

## 目的・背景

- 作者は、長い履歴に対してメモリ使用量が増え続ける問題に対し、Gated DeltaNetの再帰状態、直近のローカル注意、遠方の情報を保持するRMAを組み合わせた固定容量の履歴表現を採用したと説明している。モデルカード記載の構成では、RMAはKVグループごとに1,024件、ローカル窓は1,024位置で、256トークンごとに候補を選別・更新する。

## 収録ファイル

- 公式READMEとUSAGE.mdによると、GitHubリポジトリには推論・評価コードがあり、チェックポイントはHugging Faceから取得する。USAGE.mdはトークナイザー関連ファイルなどの取得手順も案内している。

## 実行条件

- 公式手順はPython仮想環境を作成し、同梱のTransformers wheelとリポジトリをインストールして重みを取得する構成。USAGE.mdはCPUでのPyTorch実行と、カスタム拡張なしのCUDA実行を案内している。最適化CUDA経路はLinux GPUホスト上のNVIDIA Hopperを対象とし、FLA、TileLang、causal-conv1d、FlashAttention、Tritonを使用する。CPUの既定精度はFP32、対応CUDA機器ではBF16。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式USAGE.mdの例では、リポジトリ直下で `python -I run.py demo --model checkpoints/EdgeRock-4B --backend torch --device cpu --prompt 'Compute 17 × 23.' --max-new-tokens 512` を実行する。CUDA最適化経路では `--backend cuda --profile fast` を指定する。

## 変更履歴

- 2026-12-28: 初回登録
