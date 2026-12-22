---
name: "ebook-to-mindmap"
genre: "other"
url: "https://github.com/SSShooter/ebook-to-mindmap"
repo: "SSShooter/ebook-to-mindmap"
license: "MIT"
stars: 1547
language: "TypeScript"
created: "2025-07-19"
updated: "2026-12-07"
forks: 182
open_issues: 8
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 14
size_kb: 3365
archived: false
flags: ["unverified"]
risk_notes: "内蔵モデル利用時に星星残高を消費するとREADMEに記載されていますが、必要量や料金は確認できていません。BYOK利用時のAPI料金も各プロバイダーの条件によります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135104267652653108"]
fetched_at: "2026-12-22T01:33:05.858964+00:00"
---

# ebook-to-mindmap

## 出来ること

- 公式READMEは、EPUB・PDFを構造化されたマインドマップや文章要約に変換できると説明しています。処理モードは文章要約、章ごとのマインドマップ、全書マインドマップ。READMEの機能説明では、生成結果の閲覧、章内容のプレビュー、マインドマップの画像などへのエクスポートが案内されています。

## 目的・背景

- 厚い電子書籍の内容を要約やマインドマップで整理するためのツールとして、READMEに記載されています。ここでの機能・目的の説明はREADMEに基づき、出力品質や読書時間の短縮効果を独立に確認したものではありません。

## 依存関係

- README記載の主要技術はReact 19、TypeScript、Vite、Tauri 2、Tailwind CSS、Zustandです。EPUB解析に@ s moores/epubおよびepubjs、PDF解析にpdfjs-dist、マインドマップにmind-elixirを使用すると説明されています。AIサービスはGoogle GeminiとOpenAIに対応するとREADMEにあります。

## 実行条件

- ローカル開発・Web版のREADME記載要件はNode.js 20以上、pnpm 9以上です。デスクトップ版のビルドにはRustと対象OSのTauri前提依存も必要です。BYOK方式ではGeminiまたはOpenAIのAPIキーを設定する手順があり、READMEはブラウザーからプロバイダーへ直接接続すると説明しています。CORSエラーが出る場合はデスクトップ版の利用を案内しています。API料金や各プロバイダー側の利用条件はここでは確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版の利用手順（公式README）：1. 「配置」からAIプロバイダーを選び、APIキーとモデルを設定するか、Mind Elixirアカウントで内蔵モデルを利用する。2. EPUBまたはPDFを選択する。3. 処理モードなどを設定し、「提取章节」で章を抽出する。4. 対象章を選択して「开始处理」を実行し、結果を確認する。ローカルWeb開発は、リポジトリ取得後に `pnpm install`、`pnpm dev`。READMEにはDockerの場合 `docker compose up`、デスクトップ開発の場合 `pnpm tauri:dev` とあります。

## 変更履歴

- 2026-12-22: 初回登録
