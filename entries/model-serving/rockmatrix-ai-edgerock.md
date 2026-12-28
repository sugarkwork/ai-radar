---
name: "EdgeRock"
genre: "model-serving"
url: "https://github.com/rockmatrix-ai/EdgeRock"
repo: "rockmatrix-ai/EdgeRock"
license: "Apache-2.0"
stars: 1278
language: "Python"
created: "2026-10-07"
updated: "2026-12-27"
forks: 59
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 38
size_kb: 31650
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値は作者側の報告で、独立検証は確認していません。量子化版などの精度・速度は元モデルのベンチマークから確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137373023816868132"]
fetched_at: "2026-12-28T13:15:30.164751+00:00"
---

# EdgeRock

## 出来ること

- READMEによると、EdgeRock-4Bはテキストと画像を入力として理解し、推論・コーディング・エージェント用途向けのテキストを生成するモデルです。READMEは、履歴を固定容量で保持する設計や、数学ベンチマーク、KVメモリ、推論スループットの結果も報告しています。これらの数値はリポジトリ側の説明です。

## 目的・背景

- コンテキストが増えてもKVキャッシュが増大しない推論を目指すモデルファミリーとして説明されています。READMEでは、recurrent state、local attention、Rock Memory Anchors（RMA）で履歴を保持するとしています。

## 依存関係

- READMEのクイックスタートはPython仮想環境を作成し、同梱のTransformers 5.7.0.dev0 wheelとプロジェクトをインストールする手順です。

## 実行条件

- READMEにはEdgeRock-4Bのクイックスタート手順があります。量子化版や別ランタイムには個別の条件が記載されており、READMEは元モデルのベンチマーク値が量子化版の精度・スループットを示すものではないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、`python -m venv .venv`で仮想環境を作成します。README記載のコマンドでTransformers wheelとプロジェクトをインストールし、`hf download`でEdgeRock-4Bの重みを取得します。その後、`config.json`、`configuration_edgerock.py`、`modeling_edgerock.py`をチェックポイントへコピーし、`python run.py demo --model checkpoints/EdgeRock-4B --prompt 'Solve 17 × 23, explaining your reasoning.' --max-new-tokens 2048`を実行します。

## 変更履歴

- 2026-12-28: 初回登録
