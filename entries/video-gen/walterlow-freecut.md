---
name: "FreeCut"
genre: "video-gen"
url: "https://github.com/walterlow/freecut"
repo: "walterlow/freecut"
license: "MIT"
stars: 2429
language: "TypeScript"
created: "2025-11-16"
updated: "2026-10-29"
forks: 390
open_issues: 17
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 31721
archived: false
flags: ["unverified"]
risk_notes: "READMEには末尾のTech Stack以降が含まれていないため、依存関係の全容は確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125575229799866549"]
fetched_at: "2026-12-28T21:31:23.274320+00:00"
---

# FreeCut

## 出来ること

- READMEによると、動画・音声・テキスト・画像・図形・マスク・Lottie素材を複数トラックで編集し、トリミング、トランジション、エフェクト、キーフレーム、音声調整などを行えます。プレビューと書き出しはブラウザー内で実行されます。字幕生成、文字起こし、音声合成、音楽生成などのローカルAI機能も記載されています。

## 目的・背景

- ブラウザー上で動画編集を行い、プロジェクトやメディアをローカルに保持することを目的としています。READMEでは、アップロードせず、選択したワークスペースフォルダーにプロジェクトや生成物などを通常のファイルとして保存すると説明されています。

## 依存関係

- READMEに記載された基盤技術はWebGPU、WebCodecs、Web Workers、OPFS、File System Access APIです。React 19、TypeScript、Vite+もTech Stackに記載されていますが、添付READMEが途中で終わっているため依存関係の全容は未確認です。

## 実行条件

- Node.js 22以降推奨、npm 11以降、最新のChromium系ブラウザーが必要とREADMEにあります。ChromeまたはEdge 113以降を推奨し、全機能にはWebGPU、WebCodecs、OPFS、File System Access APIが必要です。BraveではFile System Access APIが無効な場合があり、READMEに設定画面で有効化して再起動する手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/walterlow/freecut.git`、`cd freecut`、`npm install`、`npm run dev`。起動後、案内に従ってワークスペースフォルダーを選び、プロジェクトを作成してメディアを読み込み、タイムラインで編集してブラウザーから書き出します。

## 変更履歴

- 2026-12-28: 初回登録
