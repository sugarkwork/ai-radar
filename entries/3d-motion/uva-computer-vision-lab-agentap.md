---
name: "AgenTAP / TrackingBench"
genre: "3d-motion"
url: "https://github.com/UVA-Computer-Vision-Lab/agentap"
repo: "UVA-Computer-Vision-Lab/agentap"
license: "unknown"
stars: 18
language: "Python"
created: "2026-11-19"
updated: "2026-12-05"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 18347
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとTrackingBenchの2,000クエリ中595件は元データの画像を再配布できないため、完全な結果には各画像の構築が必要。GPT-6 Astra等の性能主張はREADME記載の説明であり、ここでは独立に検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126028217299730620"]
fetched_at: "2026-12-31T23:58:38.229686+00:00"
---

# AgenTAP / TrackingBench

## 出来ること

- AgenTAPは動画中の点の位置と可視性を予測し、画像ツールで回答を確認するVLMエージェント。対応点専用のファインチューニングを行わないとREADMEは説明している。TrackingBenchは272本の実動画に対する2,000件の点対応クエリを評価する。

## 目的・背景

- 点追跡の評価と、エージェントによる点の位置・遮蔽判断を扱う。READMEはAgenTAP、TrackingBench評価フレームワーク、専門家候補を公開済みと記載している。

## 依存関係

- READMEの最短手順はリポジトリをcloneして `pip install -e .` を実行する。エージェント実行では候補モデルの取得、Apptainerを必要とするコンテナ構築、CodexまたはClaude Code等のCLIが関係する。個別の依存バージョンや全依存一覧はREADME本文に記載されていない。

## 実行条件

- READMEの例では `OPENAI_API_KEY` を設定し、`trackingbench run` にモデル設定ファイルを渡して実行する。エージェント実行例はApptainerを使ってコンテナを構築する。画像が欠けたクエリを飛ばすには `--skip-missing-images` を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/UVA-Computer-Vision-Lab/agentap.git`、`cd agentap`、`pip install -e .` の順に実行。次に `trackingbench download`、`OPENAI_API_KEY` の設定、`trackingbench run --model configs/models/gpt-6-astra.yaml --out runs/gpt-6-astra --skip-missing-images` を実行する。エージェントの手順と設定は `agentap/README.md`、評価データや形式は `trackingbench/README.md` を参照。

## 変更履歴

- 2027-01-01: 初回登録
