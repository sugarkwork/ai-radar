---
name: "Intel Arc Pro B70 Inference Cookbook"
genre: "model-serving"
url: "https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook"
repo: "SergiioB/intel-arc-pro-b70-inference-cookbook"
license: "MIT"
stars: 224
language: "Python"
created: "2026-08-06"
updated: "2026-12-22"
forks: 17
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 50549
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値は特定のモデル、エンジン、ホスト、設定、測定条件に依存する。READMEも異なる環境の性能主張を本構成へ転用しないよう記載している。個別レシピの実用性は各レシピの条件と証拠を確認する必要がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2131028415012565252"]
fetched_at: "2026-12-28T00:49:05.596073+00:00"
---

# Intel Arc Pro B70 Inference Cookbook

## 出来ること

- Intel Arc Pro B60/B70でのローカル推論について、vLLM XPU、llama.cpp SYCL、EXL3-XPUなどのレシピ、失敗事例、再現手順、測定記録を参照できる。単一カード・複数カード、モデルや用途別の案内があり、カードとホストの確認、レシピの選択、クライアント接続、再現確認までの導線を掲載している。

## 目的・背景

- Intel Arc環境の推論設定を選び、条件を合わせて再現・比較するためのコミュニティ運営のcookbook。READMEは、モデルやエンジン、ホスト、結果世代が異なる場合に性能主張をそのまま適用しないこと、smoke canaryだけではモデル品質を示さないことを説明している。

## 依存関係

- リポジトリ全体で単一の依存構成は示されていない。READMEにはvLLM XPU、llama.cpp SYCL、EXL3-XPUなど複数の実行経路が記載され、利用する経路ごとに案内されたイメージ、パッチ、モデル、ホスト条件を確認する構成。

## 実行条件

- 対象はIntel Arc Pro B60/B70。レシピごとにカード数、モデル、エンジン、コンテキスト、パッチ、キャッシュ、電力、測定条件が異なる。最初のローカル実行ではREADMEが案内するSTART.mdと、対象ファミリーのordered patch matrixを確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、(1) scripts/doctor.pyでカードとホストを確認、(2) START.mdの固定された単一カード向けquick startを使う、(3) 対象モデルファミリーのイメージとパッチ順を確認、(4) クライアント設定を行い、CONFIRM-A-RECIPE.mdの手順でレシピを確認する。

## 変更履歴

- 2026-12-28: 初回登録
