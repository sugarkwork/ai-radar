---
name: "LayerAnimate"
genre: "video-gen"
url: "https://github.com/IamCreateAI/LayerAnimate"
repo: "IamCreateAI/LayerAnimate"
license: "Apache-2.0"
stars: 200
language: "Python"
created: "2025-01-15"
updated: "2025-08-22"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11161
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:27:28.155671+00:00"
---

# LayerAnimate

## 出来ること

- 入力画像から動画を生成する、レイヤー単位の制御を備えたアニメーション生成実装。READMEにはUNet版とWan2.1 1.3Bを使うDiT版が記載されている。作者は、動画を動きのパターンに基づいてレイヤーに分解し、layer capacityで抽出レイヤー数を調整できるパイプラインも公開したと説明している。

## 目的・背景

- LayerAnimate論文（ICCV 2025）の公式実装として公開。READMEは、レイヤー単位の制御や軌跡制御による構成を案内している。

## 依存関係

- README記載の導入手順はPython 3.10のconda環境を作成し、requirements.txtをインストールする。DiT版を使う場合はWan2.1を追加でインストールする。

## 実行条件

- README記載の例では、事前学習済み重みをダウンロードしてcheckpoints/に配置する。UNet版はscripts/animate_Layer.pyと各デモ設定、DiT版はscripts/infer_DiT.pyと設定ファイルを使う。ローカルデモはscripts/app.pyで起動する。実行環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得してPython 3.10のconda環境を作成し、requirements.txtをインストールする。Hugging Faceから使う版の重みを取得してcheckpoints/に配置後、UNet版は `python scripts/animate_Layer.py --config scripts/demo1.yaml --savedir outputs/sample1`、DiT版は `python scripts/infer_DiT.py --config __assets__/demos/realworld/config.yaml --savedir outputs/realworld` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
