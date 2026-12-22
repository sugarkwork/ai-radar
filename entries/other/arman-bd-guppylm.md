---
name: "GuppyLM"
genre: "other"
url: "https://github.com/arman-bd/guppylm"
repo: "arman-bd/guppylm"
license: "unknown"
stars: 4148
language: "Python"
created: "2026-03-29"
updated: "2026-12-09"
forks: 392
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9042
archived: false
flags: ["unverified"]
risk_notes: "学習時間や再現性はREADMEの記載に基づくもので、独立した実行確認はありません。APIのライセンス情報はunknownですが、READMEにはMITと記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122503739286384800"]
fetched_at: "2026-12-22T11:06:56.157181+00:00"
---

# GuppyLM

## 出来ること

- READMEによると、約870万パラメータの小型言語モデルを学習・実行できます。Colabで学習する手順、事前学習済みモデルを使ったColabチャット、ブラウザーでの推論、ローカルでのチャット手順が案内されています。モデルは魚のGuppyとして短い小文字の文を返す設計です。

## 目的・背景

- READMEでは、データ生成、トークナイザー、モデル構造、学習ループ、推論の一連の流れを通じて、言語モデル学習の仕組みを学ぶことを目的としています。大規模モデルの性能を目指すものではなく、各構成要素を理解するための小型モデルと説明されています。

## 依存関係

- ローカル実行例では `torch` と `tokenizers` を `pip install` で導入します。Colab学習ではデータセットを取得し、トークナイザーとモデルを学習する手順が記載されています。

## 実行条件

- READMEのColab学習手順はランタイムをT4 GPUに設定して全セルを実行するものです。READMEは単一GPUで約5分としていますが、実行環境や再現性は独立確認されていません。ローカル実行例は `python -m guppylm chat` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Colabの学習ノートブックを開き、ランタイムをT4 GPUに設定して全セルを実行します。READMEによると、データセット取得、トークナイザー学習、モデル学習、テストが進みます。ローカルで試す場合は `pip install torch tokenizers` の後に `python -m guppylm chat` を実行します。

## 変更履歴

- 2026-12-22: 初回登録
