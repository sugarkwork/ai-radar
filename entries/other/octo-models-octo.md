---
name: "Octo"
genre: "other"
url: "https://github.com/octo-models/octo"
repo: "octo-models/octo"
license: "MIT"
stars: 1876
language: "Python"
created: "2023-12-13"
updated: "2024-07-31"
forks: 290
open_issues: 101
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 26039
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135015683885088938"]
fetched_at: "2026-12-22T00:41:19.505794+00:00"
---

# Octo

## 出来ること

- 公式READMEによると、Octoは多様なロボット軌跡で学習した汎用ロボットポリシーです。複数のRGBカメラ入力に対応し、ロボットアームを制御でき、言語コマンドまたは目標画像で指示できます。事前学習済みモデルの推論、新しい観測・行動空間へのファインチューニング、Gym環境および実機WidowXでの評価例が案内されています。性能・適用範囲の説明はREADME記載で、独立した実測ではありません。

## 目的・背景

- READMEはOctoを、800k件のロボット軌跡で学習したTransformerベースの拡散ポリシーとして説明しています。新しい感覚入力、行動空間、ロボット形態に合わせ、小規模な対象領域データセットとアクセス可能な計算資源でファインチューニングできる設計としています。

## 依存関係

- READMEの基本インストール手順は、Python 3.10のConda環境を作成し、リポジトリをeditable installしてrequirements.txtを導入するものです。GPU利用時はJAX 0.4.20のCUDA 11向けパッケージ、TPU利用時はJAX 0.4.20のTPU向けパッケージを追加する手順が示されています。

## 実行条件

- READMEにはPython 3.10の環境作成手順と、GPU・TPU向けJAX導入例があります。事前学習の再現についてはTPUv4-128 podでOcto-Sが8時間、Octo-Bが14時間とREADMEが報告しています。再現用データセットは前処理後で約1.2TBとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、インストール後に`from octo.model.octo_model import OctoModel`を読み込み、`OctoModel.load_pretrained("hf://rail-berkeley/octo-base-1.5")`で事前学習済みモデルを読み込みます。READMEには、デバッグ用データセットでファインチューニングを実行してインストールを確認するコマンド例もあります: `python scripts/finetune.py --config.pretrained_path=hf://rail-berkeley/octo-small-1.5 --debug`。ここでは実行確認をしていません。

## 変更履歴

- 2026-12-22: 初回登録
