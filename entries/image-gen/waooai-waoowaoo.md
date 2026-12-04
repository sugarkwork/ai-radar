---
name: "waoowaoo"
genre: "image-gen"
url: "https://github.com/waooAI/waoowaoo"
repo: "waooAI/waoowaoo"
license: "unknown"
stars: 15012
language: "TypeScript"
created: "2026-01-22"
updated: "2026-09-21"
forks: 3242
open_issues: 143
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 12630
archived: false
flags: ["unverified"]
risk_notes: "プレビュー版で、READMEは不具合や未完成部分が残ると説明している。利用可能なモデルと料金はプロバイダーに依存する。音楽・ナレーション機能はプレビューに含まれない。現在のライセンス情報はAPIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Chenfacai0/status/2126369461292687436"]
fetched_at: "2026-11-29T01:39:27.539918+00:00"
---

# waoowaoo

## 出来ること

- アシスタントと相談しながら制作の概要をまとめ、参照素材をアップロードして、生成した画像や動画をキャンバス上で整理・確認できます。選択したモデルに応じたアスペクト比、長さ、解像度、参照画像の役割を使い分けられ、既存の結果を元の結果を残したまま別バージョンにできます。利用できる生成モードはモデルによって異なります。

## 目的・背景

- 画像・動画の制作アイデアを育て、参照素材と生成物をプロジェクト内のキャンバスで管理・改善するためのAIクリエイティブワークスペースです。READMEではプレビュー版とされ、不具合や未完成部分が残ると説明されています。

## 依存関係

- 推奨されるセルフホスト方法はDockerの事前ビルド済みイメージです。構成要素としてNext.js、MySQL、Prisma、Temporal、Redis、MinIO、NextAuth.jsなどがREADMEに記載されています。AIタスクにはOpenRouterの設定が必要で、プロバイダーへの呼び出しは利用者自身のアカウントに課金されます。

## 実行条件

- セルフホストのプレビュー配布ではDockerイメージの利用が推奨されています。利用者のマシン上でセットアップするにはDockerとOSに応じた環境が必要です。プロジェクトデータとメディアはローカルのデータベースおよびプライベートMinIOストレージに保存され、AIタスクを依頼するとプロンプトと参照素材がプロバイダーに送信されます。利用可能なモデルと料金はプロバイダーに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startは、ターミナルを使えるローカルのコーディングアシスタントにREADME、docs/INSTALL.md、選択したGitHub Releaseを先に読ませ、公開プレビューリリースと事前ビルド済みDockerイメージでセットアップする手順を示しています。起動後、プロフィールのAPI configurationでOpenRouter APIキーを設定します。APIキーはチャットやサポートログに貼らないようREADMEが案内しています。

## 変更履歴

- 2026-12-04: 初回登録
