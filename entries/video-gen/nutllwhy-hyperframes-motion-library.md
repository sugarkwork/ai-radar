---
name: "HyperFrames Motion Library"
genre: "video-gen"
url: "https://github.com/nutllwhy/hyperframes-motion-library"
repo: "nutllwhy/hyperframes-motion-library"
license: "MIT"
stars: 339
language: "HTML"
created: "2026-07-02"
updated: "2026-10-28"
forks: 35
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 26093
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:33:40.865457+00:00"
---

# HyperFrames Motion Library

## 出来ること

- HyperFramesをレンダリング核とする動画動效テンプレート集です。READMEによると、27個の情報テンプレートで4種類の画風を利用でき、文案・数値・色などをパラメータで変更できます。対応テンプレートでは横画面と縦画面を切り替えられます。バッチ工作台ではmotion-plan.jsonを読み込み、タスクの編集や順序変更、形式選択、ローカル一括レンダリングができます。

## 目的・背景

- 動画ごとに動效を一度限りで作るのではなく、再利用・拡張できるテンプレート資産として蓄積することを目的としています。READMEには、テンプレートの追加規約やAgent向けの利用・拡張ガイドが記載されています。

## 依存関係

- READMEの記載では、利用時にNode.js環境でnpm installを実行します。動画レンダリングはChrome、FFmpeg、HyperFramesを呼び出します。透明MOVの変換にはFFmpegが必要です。

## 実行条件

- README記載の基本手順は、リポジトリをcloneし、npm install、npm run devを実行して表示されたアドレスを開くことです。オンラインデモは静的ページで、クラウドレンダリングは行わず、文案やデータを変えて動画を生成する場合はローカル実行が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`git clone https://github.com/nutllwhy/hyperframes-motion-library.git`、`cd hyperframes-motion-library`、`npm install`、`npm run dev`。ブラウザでテンプレートのパラメータを編集し、プレビューや草稿動画を生成します。

## 変更履歴

- 2026-12-04: 初回登録
