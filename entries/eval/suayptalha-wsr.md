---
name: "wsr: weight-space reading and programming"
genre: "eval"
url: "https://github.com/suayptalha/wsr"
repo: "suayptalha/wsr"
stars: 55
forks: 6
open_issues: 0
size_kb: 325
language: "Python"
created: "2026-11-11"
updated: "2026-11-23"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 11
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121773186425487804"]
fetched_at: "2026-12-16T21:37:46.253673+00:00"
---

# wsr: weight-space reading and programming

## 出来ること

- READMEによると、モデルの重み編集について、編集後のモデルを実行して得た結果と、重みを読むエージェントによる効果予測を比較する評価ハーネスです。重みを直接編集するreading、writing、programの各機能も説明されています。これらはREADMEに記載された機能説明で、独立した実測結果ではありません。

## 目的・背景

- READMEは、モデルを実行せずに重み編集の影響を読み取れるか、また重みを編集できるかを評価するツールと説明しています。論文「Weight-Space Reading」の評価ハーネスとして位置づけられています。READMEには論文の結果はリポジトリに含まれないとあります。

## 依存関係

- READMEのインストール例では、Transformersバックエンドとレポート用に`pip install -e ".[hf,report]"`、任意でvLLM、Anthropic、JEPA world models用の追加依存を指定しています。エージェント用コードを隔離するsandboxのDockerイメージもビルドします。

## 実行条件

- Python 3.10以上。編集を測定するには対象モデルを実行する必要があり、READMEはGPUを強く推奨しています。readingおよびprogrammingエージェントにはGPU不要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart: `git clone https://github.com/suayptalha/wsr && cd wsr`、`pip install -e ".[hf,report]"`、`docker build -t wsr-sandbox sandbox/`を実行し、`wsr init`で設定ファイルを作成します。`wsr.yaml`で対象モデルとエージェントを設定し、`wsr doctor`で環境を確認してから、`wsr run experiments/quickstart.yaml`を実行します。READMEの説明では、quickstartは小規模なtoy suiteを使い、約25件の編集を0.5Bチャットモデルで測定します。

## 変更履歴

- 2026-12-16: 初回登録
