---
name: "sprite-gen"
genre: "image-gen"
url: "https://github.com/aldegad/sprite-gen"
repo: "aldegad/sprite-gen"
license: "Apache-2.0"
stars: 4257
language: "Python"
created: "2026-05-12"
updated: "2026-11-21"
forks: 450
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 80790
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/Y0urDumble/status/2119793194435027220"]
fetched_at: "2026-11-25T08:25:45.541370+00:00"
---

# sprite-gen

> 出典の確認日時: 2026-11-25 08:24 UTC ～ 2026-11-25 08:25 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、1枚の画像から行ごとに画像生成を進め、キャラクターの同一性を保ちながら背景を透過し、各ポーズを切り出して、フレーム配置情報を含むランタイム用アトラスを作成する。動画モデルを使うループ生成、生成結果を比較・調整するキュレーション画面、画像の切り抜きやシート分割、色違いの生成、エンジン向け書き出し、既存素材からのシーン作成なども記載されている。

## 目的・背景

- READMEは、一般的な画像モデルによるスプライトシートではフレームごとの顔の変化、背景の透過不良、ポーズの重なりや位置ずれなどが起こり、ゲームエンジンで使える素材になりにくいという課題を挙げている。sprite-genは、画像生成後の透過処理、ポーズ切り出し、アトラス化や確認工程をまとめるツールとして説明されている。

## 依存関係

- READMEのQuickstartでは、PillowとNumPyをインストールし、仮想環境内で `pip install -e .` を実行する手順が示されている。画像・動画生成には外部プロバイダーやモデルを使う手順も記載されている。

## 実行条件

- READMEは、新規の仮想環境を作成し、その仮想環境を唯一サポートされるインタープリターとして使うよう案内している。Quickstartの例では `python3 -m venv .venv`、仮想環境の有効化、`pip install -e .` の後に `sprite-gen --help` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、仮想環境を作成・有効化して `pip install -e .` を実行し、`sprite-gen --help` でコマンドを確認する。アトラス生成の例では `sprite-gen prepare --out-dir <run> --character-id <id> --base-image base.png` の後に `sprite-gen gen-set --run-dir <run> --provider codex`、続いて `sprite-gen extract --run-dir <run>` を実行する。

## 変更履歴

- 2026-12-05: 初回登録
