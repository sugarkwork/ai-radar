---
name: "OpenDroneMap (ODM)"
genre: "other"
url: "https://github.com/OpenDroneMap/ODM"
repo: "OpenDroneMap/ODM"
license: "AGPL-3.0"
stars: 6732
language: "Python"
created: "2014-09-25"
updated: "2026-12-16"
forks: 1349
open_issues: 124
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 27
size_kb: 13650
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123846336219169151"]
fetched_at: "2026-12-26T03:57:56.367004+00:00"
---

# OpenDroneMap (ODM)

## 出来ること

- JPEG・TIFF・DNGの空撮画像を処理して、分類点群、テクスチャ付き3Dモデル、地理参照付き正射画像、標高モデルを生成できます。対応OSはWindows、Mac、LinuxとREADMEに記載されています。動画からの画像自動抽出はバージョン3.0.4以降に対応し、GPS情報を含むSRT字幕ファイルも利用できます。

## 目的・背景

- コマンドラインで空撮画像を処理するツールです。スクリプトや他ソフトウェアとの連携に向くとREADMEで説明されています。

## 依存関係

- 最も簡単な実行方法としてDockerが案内されています。ソースから開発・ビルドする場合はpixiが必要で、WindowsではVisual Studio 2022またはBuild ToolsのC++開発機能とWindows 10/11 SDKが必要とされています。

## 実行条件

- Dockerを利用する場合、Dockerをインストールして正常に動作する状態にします。入力画像を`images`フォルダに置き、`docker run`でデータセットのディレクトリをマウントして実行します。GPUによるSIFT特徴抽出にはGPU用イメージ、`--gpus all`、`--feature-type sift`を指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Dockerを導入します。
2. JPEG・TIFF・DNG画像を`images`フォルダに置きます。
3. `docker pull opendronemap/odm`を実行します。
4. READMEのOS別`docker run`例でデータセットをマウントし、`--project-path`とプロジェクト名を指定して実行します。
5. 出力は`odm_texturing/odm_textured_model.obj`などのプロジェクト内フォルダに保存されます。DSMを生成する例では`--dsm`を追加します。

## 変更履歴

- 2026-12-26: 初回登録
