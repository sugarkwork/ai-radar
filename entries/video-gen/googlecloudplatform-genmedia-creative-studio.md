---
name: "GenMedia Creative Studio"
genre: "video-gen"
url: "https://github.com/GoogleCloudPlatform/genmedia-creative-studio"
repo: "GoogleCloudPlatform/genmedia-creative-studio"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEは、このプロジェクトがGoogleの公式サポート対象ではなく、デモ目的であり本番環境向けではないと明記。Vertex AIの利用にはGoogle Cloudプロジェクトと有効なVertex AIが必要。実機での動作は独立検証していない。"
stars: 1268
forks: 378
open_issues: 15
size_kb: 357996
language: "Jupyter Notebook"
created: "2024-08-15"
updated: "2026-12-23"
archived: false
commits_30d: 87
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:54:49.704480+00:00"
---

# GenMedia Creative Studio

## 出来ること

- Vertex AI上の生成メディアモデルを探索し、連結して利用するWebアプリ。READMEでは動画、画像、音楽、音声、テキスト生成に加え、Storyboarder、Character Consistency、Interior Designなどのクリエイティブワークフローと、生成物を保存・閲覧するメディアライブラリを挙げている。

## 目的・背景

- Google Cloudの生成メディアモデルと複数段階の制作ワークフローを試すためのデモプロジェクト。READMEは本番環境での利用を意図していないと説明している。

## 依存関係

- README記載のコアアプリ要件はPython 3.14以降、Mesop、FastAPI、Vertex AIを有効にしたGoogle Cloudプロジェクト。生成物の保存とAsset LibraryにはFirestore Standardの(default)データベースとCloud Storageバケットが必要。

## 実行条件

- READMEのQuick Startでは、リポジトリを取得し、Google CloudのApplication Default Credentialsで認証してPROJECT_IDを設定後、uv sync、uv run main.pyで起動する。Chromeが推奨されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、uvを用意してリポジトリをcloneし、gcloud auth application-default loginで認証する。dotenv.templateから.envを作りPROJECT_IDを設定し、uv syncの後にuv run main.pyを実行する。

## 変更履歴

- 2026-12-24: 初回登録
