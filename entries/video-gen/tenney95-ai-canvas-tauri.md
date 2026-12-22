---
name: "AI Canvas Tauri"
genre: "video-gen"
url: "https://github.com/Tenney95/AI-Canvas-tauri"
repo: "Tenney95/AI-Canvas-tauri"
license: "unknown"
stars: 496
language: "TypeScript"
created: "2026-05-27"
updated: "2026-12-21"
forks: 97
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 68941
archived: false
flags: ["unverified"]
risk_notes: "機能はバージョンにより異なり、READMEは対応版のデスクトップインストーラーを基準としています。ライセンス欄は取得データで不明で、READMEでは現行LICENSEの条項が適用され、Star 10,000到達後にMITへ変更する計画とされています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122211393554243748"]
fetched_at: "2026-12-21T16:32:11.863979+00:00"
---

# AI Canvas Tauri

## 出来ること

- 公式READMEによると、脚本、分鏡、画像、動画、音声などを接続可能なキャンバスノードとして整理できます。短劇はエピソードごとに独立したキャンバスを持ち、キャラクターライブラリと素材を作品全体で共有できます。分鏡から画像・動画生成ノードへ接続でき、字幕や配音を内蔵動画編集器へ送り、タイムラインを編集できます。ComfyUIワークフローと対話Agentにも対応するとREADMEは説明しています。

## 目的・背景

- 脚本、分鏡、生成メディア、素材管理を一つの創作キャンバスにまとめることを目的とする、ローカル優先のデスクトップアプリです。上記の機能・効果は公式READMEの説明であり、独立した実機検証結果ではありません。

## 依存関係

- README記載の技術スタックはTauri 2、Rust、React 19、TypeScript 6、React Flow 12、Zustand 5、Tailwind CSS 3、IndexedDBです。

## 実行条件

- README記載の開発環境要件はNode.js（Vite 8の実行要件を満たすもの。現行LTS推奨）、npm、Rust stable toolchain、対象プラットフォーム向けTauriシステム依存です。Windowsでビルドする場合はVisual Studio Build Tools 2022と「使用 C++ のデスクトップ開発」ワークロードが必要です。ユーザープラグイン、ファイルシステム機能、独立ウィンドウ、3Dディレクター台などはTauriデスクトップ環境に依存するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの開発手順：1. Node.js、npm、Rust stableおよび対象OS向けTauri依存を用意する。2. リポジトリで `npm install` を実行する。3. Web前端のみなら `npm run dev`、Tauriデスクトップ版なら `npm run tauri dev` を実行する。これはREADME掲載の手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
