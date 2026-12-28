---
name: "Gemini API Veo 3 & Nano Banana Quickstart"
genre: "image-gen"
url: "https://github.com/google-gemini/veo-3-nano-banana-gemini-api-quickstart"
repo: "google-gemini/veo-3-nano-banana-gemini-api-quickstart"
license: "Apache-2.0"
stars: 340
language: "TypeScript"
created: "2025-08-15"
updated: "2026-11-06"
forks: 108
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 3018
archived: true
flags: ["unverified"]
risk_notes: "リポジトリはアーカイブ済みで、README記載の gemini-2.5-flash-image-preview、imagen-4.0-fast-generate-001、veo-3.0-* は提供終了と記載されています。記載された手順で現在も利用できるかは確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/flxrnc/status/2131124404356546573"]
fetched_at: "2026-12-28T02:11:41.537264+00:00"
---

# Gemini API Veo 3 & Nano Banana Quickstart

## 出来ること

- READMEによると、統合UIからテキストによる画像生成、画像の編集・複数画像の合成、テキストまたは初期画像からの動画生成を行う構成です。生成した画像・動画のダウンロードと、ブラウザー上での動画トリミングも記載されています。参照モデルは提供終了とREADMEに明記されています。

## 目的・背景

- GoogleのGemini APIを使うUIを学び、自作するための軽量なNext.js quickstartとして説明されています。READMEは公式Google製品ではないと明記しています。

## 依存関係

- READMEにはNext.js、React、Tailwind CSS、Gemini APIが記載されています。

## 実行条件

- README記載のローカル開発手順ではNode.jsとnpm（またはyarn/pnpm）、GEMINI_API_KEY、依存関係のインストールが必要です。READMEは、そこで挙げるVeo 3、Imagen 4、Gemini 2.5 Flash ImageがGemini API有料 tier の対象と説明していますが、同じREADMEが参照モデルの提供終了も告知しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、GEMINI_API_KEYを環境変数またはプロジェクトルートの.envに設定し、依存関係をインストールして開発サーバーを起動する流れです。READMEのコマンドは `npm install`、続いて `npm run dev` です。参照モデルの提供終了が告知されているため、現在の実行可否は未確認です。

## 変更履歴

- 2026-12-28: 初回登録
