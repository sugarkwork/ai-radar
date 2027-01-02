---
name: "WorldVerse-AR T8"
genre: "video-gen"
url: "https://github.com/T8mars/Comfyui-WorldVerse-T8"
repo: "T8mars/Comfyui-WorldVerse-T8"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-12-27"
updated: "2026-12-29"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 14823
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2137491029569966205"]
fetched_at: "2027-01-01T23:13:12.241202+00:00"
---

# WorldVerse-AR T8

## 出来ること

- 1枚の画像からカメラ移動を設計し、推近・横移動・周回のプレビュー、カメラ位置の比較、後半部分の撮り直しを行い、動画または連番画像を書き出せるとREADMEに記載されています。ComfyUI向けの23個のネイティブV3ノードとWindows Studioが案内されています。

## 目的・背景

- カメラ移動を先にプレビューし、ショットを生成・比較してから仕上げるワークフローを提供するプロジェクトです。

## 依存関係

- ComfyUI版はComfyUIと同梱のrequirements.txtに記載された依存関係を使います。Studioの新規導入には64ビットPython 3.12が必要です。生成にはBF16対応のNVIDIA CUDA GPUとWorldVerseモデルが必要とREADMEに記載されています。個別の依存パッケージや対応GPUの詳細は、添付READMEだけでは確認できません。

## 実行条件

- ComfyUI版はComfyUIのPython環境にノード依存関係をインストールしてホストを再起動します。Studio版はWindows-App.zipを展開し、初回はSetup.cmdを実行してから起動します。モデルは別途用意して配置またはディレクトリ指定します。READMEは生成にBF16対応NVIDIA CUDA GPUが必要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI Managerで`worldverse-t8`（公開者`t8star`）を検索して1.2.0以降を導入するか、配布ZIPを`ComfyUI/custom_nodes/`に展開します。手動導入ではComfyUI自身のPythonでREADME記載のrequirements.txtをインストールし、ComfyUIを再起動します。
2. Hugging Faceから完全なモデルディレクトリを取得し、`ComfyUI/models/worldverse/`に置くか、外部モデルパスを指定します。
3. example_workflowsの16を開き、開始画像とシーン説明を設定します。READMEの例では416×240、32フレーム、8 fpsでショットを試します。

## 変更履歴

- 2027-01-02: 初回登録
