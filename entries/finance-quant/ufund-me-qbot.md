---
name: "Qbot"
genre: "finance-quant"
url: "https://github.com/UFund-Me/Qbot"
repo: "UFund-Me/Qbot"
license: "MIT"
stars: 18949
language: "Jupyter Notebook"
created: "2022-11-23"
updated: "2026-03-11"
forks: 2634
open_issues: 75
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 380245
archived: false
flags: ["unverified"]
risk_notes: "READMEは戦略による収益比の向上を掲げていますが、裏付けとなるバックテスト期間、手数料、検証条件は確認できません。実取引での効果や成果は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:42:31.898770+00:00"
---

# Qbot

## 出来ること

- 公式READMEは、データ取得、取引戦略の開発、戦略バックテスト、模擬取引、実取引までを含む量的投資研究プラットフォームと説明しています。また、機械学習・強化学習・深層学習による戦略開発や自動因子探索、株式・ファンド・先物・暗号資産を扱う設計を掲げています。これらはREADMEに記載された機能説明であり、実機での動作や投資成果を独立に確認したものではありません。

## 目的・背景

- 作者は、AI技術を量的投資に活用することを目的に挙げ、データ層・戦略層・取引エンジンを分けた設計や、戦略研究のためのバックテスト・模擬取引・実取引を説明しています。収益性を示す独立した検証結果は確認できません。

## 依存関係

- READMEのQuick Startでは `dev/requirements.txt` のインストールを案内しています。個別の依存パッケージ一覧はこのREADME抜粋からは確認できません。

## 実行条件

- READMEは Python 3.8 と 3.9 でテストしたと記載し、他のバージョンは未テストとしています。実行にはPythonの基礎知識が必要とも説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/UFund-Me/Qbot --depth 1` で取得し、`cd Qbot` の後に `pip install -r dev/requirements.txt` を実行します。続けて `export PYTHONPATH=${PYTHONPATH}:$(pwd):$(pwd)/backend/multi-fact/mfm_learner` を設定し、`python main.py` で起動します。Macでは `pythonw main.py` を使うようREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
