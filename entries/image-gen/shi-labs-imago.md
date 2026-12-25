---
name: "Imago"
genre: "image-gen"
url: "https://github.com/SHI-Labs/Imago"
repo: "SHI-Labs/Imago"
flags: ["unverified"]
risk_notes: "掲載されているベンチマーク値はREADME記載の評価結果であり、独立実測ではありません。評価は7ベンチマークの平均をKimi-K2.6で判定し、視覚的評価にはDrawBench上のPickScoreを使用したと記載されています。"
stars: 13
forks: 1
open_issues: 1
size_kb: 1479
language: "Python"
created: "2026-12-09"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133156525283680374"]
fetched_at: "2026-12-25T23:48:35.828437+00:00"
---

# Imago

## 出来ること

- 事前学習済みテキスト画像生成モデルを、アーキテクチャを変えずに強化するオンライン強化学習の学習コードとレシピを提供。READMEではImago-2B、4B、6B、8Bの再現を対象とし、学習済み重みを使った画像生成手順も掲載しています。

## 目的・背景

- 複数要素を含むプロンプトへの対応を高めることを目的とした構成として、ProbScore報酬、短文から長文へ進むカリキュラム、Tree samplingとDAVE、DiffusionNFTとNormRegを説明しています。これらの説明と効果はREADMEの記載に基づきます。

## 依存関係

- 学習にはREADME記載のPython 3.10〜3.12、requirements.txt、編集可能モードでのリポジトリ導入が必要です。報酬モデルはvLLM用の別環境で提供し、Qwen3.5-9Bを使う手順が示されています。

## 実行条件

- READMEでは学習時に80 GB GPUをImago-2Bで最低1基、4Bで3基、6Bと8Bで各4基必要としています。学習は可視GPUを使用し、複数ノードではSlurmまたは各ノードの環境変数設定、共有パス、報酬サーバーへの接続が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを取得してPython 3.10〜3.12の仮想環境と依存関係を用意し、`scripts/prepare_data.py`を実行、別環境でvLLMの報酬サーバーを起動、`imago-train`でStage 1とStage 2を順に学習する流れです。生成だけ行う場合はdiffusers等を導入し、`scripts/sample.py`にモデル名とプロンプトを渡します。

## 変更履歴

- 2026-12-25: 初回登録
