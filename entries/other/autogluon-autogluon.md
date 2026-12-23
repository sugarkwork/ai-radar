---
name: "AutoGluon"
genre: "other"
url: "https://github.com/autogluon/autogluon"
repo: "autogluon/autogluon"
stars: 10876
forks: 1243
open_issues: 473
size_kb: 29134
language: "Python"
created: "2019-07-29"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 16
commits_90d: 94
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:18.934096+00:00"
---

# AutoGluon

## 出来ること

- 表形式データや時系列データなどに対する機械学習を自動化し、複数のモデルから用途に合う組み合わせを選ぶとREADMEは説明しています。市場予測への適合性や投資上の効果は、この資料では確認できません。

## 目的・背景

- 少ないコードで機械学習モデルを構築するためのツールとして紹介されています。

## 依存関係

- READMEは `pip install autogluon` によるインストールを案内しています。追加依存関係の詳細はREADME本文では確認できません。

## 実行条件

- README記載の対応環境はPython 3.10〜3.13、Linux・macOS・Windowsです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`from autogluon.tabular import TabularPredictor` を読み込み、`TabularPredictor(label="class").fit("train.csv", presets="best")` で学習し、`predictor.predict("test.csv")` で予測します。

## 変更履歴

- 2026-12-23: 初回登録
