---
name: "HOI-Diff"
genre: "3d-motion"
url: "https://github.com/neu-3dvi/HOI-Diff"
repo: "neu-3dvi/HOI-Diff"
license: "MIT"
stars: 173
language: "Python"
created: "2023-11-29"
updated: "2025-11-22"
forks: 13
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20496
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2136016534107455841"]
fetched_at: "2026-12-24T11:24:19.416777+00:00"
---

# HOI-Diff

## 出来ること

- READMEでは、テキストから3D人物・物体のインタラクションを生成する手順を案内しています。事前学習済みモデルを使った生成例として、テストセットのプロンプトまたはテキストファイルを入力するコマンドが掲載されています。SMPLメッシュの可視化・レンダリング手順もあります。

## 目的・背景

- READMEの記載では、HOI-Diffは拡散モデルを用いたテキスト駆動の3D人物・物体インタラクション合成を扱います。

## 依存関係

- READMEのセットアップ手順では、ffmpeg、conda環境（environment.yml）、spaCyの英語モデルen_core_web_sm、OpenAI CLIP、SMPL関連ファイル、GloVe、T2M評価器、PointNet++を案内しています。レンダリング用にはprepare/requirements_render.txtの依存関係も指定されています。

## 実行条件

- READMEにはconda環境t2hoiの作成・有効化と、事前学習済みモデルの配置後に生成コマンドを実行する手順があります。SMPLifyを実行するメッシュ生成スクリプトにはGPUが必要と記載されています。Blenderによるレンダリング手順も示されています。OS全般の対応範囲はREADMEで明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、ffmpegとconda環境を準備し、記載された依存ファイル・事前学習済みモデルを配置します。その後、`python -m sample.local_generate_obj`に`--model_path`、`--input_text`などを指定して実行します。

## 変更履歴

- 2026-12-24: 初回登録
