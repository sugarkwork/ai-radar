---
name: "FLAML"
genre: "other"
url: "https://github.com/microsoft/FLAML"
repo: "microsoft/FLAML"
stars: 4443
forks: 608
open_issues: 223
size_kb: 280640
language: "Jupyter Notebook"
created: "2020-08-20"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 31
commits_90d: 63
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135163854695055577"]
fetched_at: "2026-12-23T04:09:05.631387+00:00"
---

# FLAML

## 出来ること

- 公式READMEでは、機械学習・AIワークフローの自動化、モデル選択、ハイパーパラメーター最適化を行う軽量Pythonライブラリと説明されています。分類・回帰のモデル探索や、ユーザー定義関数のチューニング例が掲載されています。

## 目的・背景

- READMEによると、限られた計算資源で機械学習タスクのモデル探索や調整を行い、評価コストや制約を含む広い探索空間にも対応することを目指しています。

## 依存関係

- 基本インストールでは最小限の依存関係が導入され、機能に応じて追加オプションを選びます。AutoML用には flaml[automl]、AutoFE用には flaml[autofe] が例示されています。

## 実行条件

- READMEではPython 3.10〜3.15をサポート対象としています。他のPython版ではコア機能が動く場合があるものの、モデル全体のサポートは保証されないと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pip install flaml でインストールできます。AutoMLを使う場合は pip install "flaml[automl]" とし、Pythonで from flaml import AutoML、automl = AutoML()、automl.fit(X_train, y_train, task="classification") の順に実行する例がREADMEにあります。

## 変更履歴

- 2026-12-23: 初回登録
