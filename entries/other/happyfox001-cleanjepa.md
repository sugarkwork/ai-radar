---
name: "CleanJepa"
genre: "other"
url: "https://github.com/HappyFox001/CleanJepa"
repo: "HappyFox001/CleanJepa"
license: "MIT"
stars: 840
language: "Python"
created: "2026-11-30"
updated: "2026-12-25"
forks: 80
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5206
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応範囲はプロジェクトの説明に基づき、独立した実機検証は行っていません。Quick startのMicroduck手順はuvとCUDA GPU 1台を必要とすると記載されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2133111402650873958"]
fetched_at: "2026-12-26T03:59:59.363447+00:00"
---

# CleanJepa

## 出来ること

- READMEによると、画像・動画・マルチモーダルのJEPAと行動条件付き潜在世界モデルを組み立てられるPyTorchフレームワークです。エンコーダー、マスキング、予測器、目的関数、プランナーなどをレジストリ経由で組み合わせ、学習レシピや評価用プローブ、検索、計画の機能を提供すると説明されています。公式重みの読み込みや分散学習関連の機能もREADMEに記載されていますが、性能や実用性は独立検証していません。

## 目的・背景

- READMEは、読みやすくモジュール化されたPyTorch実装を掲げ、抽象化されたTrainerに隠れない明示的な学習ループと、YAMLプリセットによる構成を説明しています。

## 依存関係

- READMEのライブラリ例はPyTorchを使用します。Quick startのMicroduck例ではuv、Microduck RL（MuJoCo Warp）とCUDA GPU 1台を必要とすると記載されています。各レシピ全体の依存関係はREADMEだけでは確定できません。

## 実行条件

- READMEのバッジにはPython 3.10以上、PyTorch 2.1以上とあります。Microduck Quick startにはCUDA GPU 1台が必要と明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ライブラリ利用では `pip install cleanjepa` の後、Pythonから `cleanjepa` のクラスをimportする例がREADMEにあります。Microduck例では、CleanJepaとMicroduck RLをcloneし、uvでMicroduck環境を用意してから、`microduck_ice_jepa.py train-jepa`、続けて `microduck_ice_soccer.py train-soccer` を実行する手順が掲載されています。README記載のコマンド例であり、実行確認はしていません。

## 変更履歴

- 2026-12-26: 初回登録
