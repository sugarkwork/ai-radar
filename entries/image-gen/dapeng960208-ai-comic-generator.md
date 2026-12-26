---
name: "AI Comic Generator"
genre: "image-gen"
url: "https://github.com/Dapeng960208/AI-Comic-Generator"
repo: "Dapeng960208/AI-Comic-Generator"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順は作者による記載で、独立した動作確認はしていません。GitHub APIのlicense値はunknownですが、README本文にはMIT Licenseの文面があります。 GitHub APIでライセンスを確認できていません。"
stars: 29
forks: 6
open_issues: 1
size_kb: 199772
language: "Python"
created: "2026-01-17"
updated: "2026-01-28"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124187584481915139"]
fetched_at: "2026-12-26T15:45:44.139781+00:00"
---

# AI Comic Generator

## 出来ること

- READMEによると、ストーリー案から脚本と漫画の分镜をJSON形式で生成し、キャラクター設定画を作成できます。各コマのプロンプトや登場人物、動作を編集し、単コマの再描画や一括生成ができます。前のコマやキャラクター画像を参照して生成する機能も説明されています。

## 目的・背景

- 漫画制作のストーリー、キャラクター設定、分镜情報を構造化JSONで管理し、プロジェクト内で一貫して扱うことを目的とするツールとしてREADMEに紹介されています。

## 依存関係

- README記載の構成は、バックエンドがFastAPI、SQLite、SQLModel、フロントエンドがVue 3、Vite、Element Plus、Pinia、Axiosです。AIサービスにはGoogle Geminiを使用し、README記載のモデルはテキストがgemini-3-flash-preview、画像がgemini-3-pro-image-previewです。

## 実行条件

- READMEではPython 3.9以降、Node.js 16以降、pnpm、Gemini APIアクセスが可能なGoogle Cloud API Keyを前提としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、backendで仮想環境を作成してrequirements.txtから依存関係を導入し、AlembicでDBを初期化・更新してバックエンドを起動します。frontendでpnpm installを実行してからpnpm devで起動します。画面のModelsからGoogle API Keyを設定し、プロジェクトを作成してストーリー案と全体スタイルを入力後、「Generate Storyboard Config」でキャラクター一覧と分镜脚本を生成します。

## 変更履歴

- 2026-12-26: 初回登録
