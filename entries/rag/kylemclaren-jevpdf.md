---
name: "JevPDF"
genre: "rag"
url: "https://github.com/kylemclaren/jevpdf"
repo: "kylemclaren/jevpdf"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-09-22"
updated: "2026-09-23"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16538
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2138991298380009787"]
fetched_at: "2027-01-02T07:16:56.226739+00:00"
---

# JevPDF

## 出来ること

- PDFのテキストを抽出し、質問の意味に合う行を評価してページ上で強調表示する。READMEによると、完全一致検索もあり、意味検索では各行についてJevに「この行は質問に答えているか」を評価させる。該当行がない場合は近い行を表示するという説明もある。これらの動作・効果はREADMEに記載された作者の説明。

## 目的・背景

- READMEは、検索したい内容の正確な語句を思い出せないPDF検索を想定している。埋め込み・ベクトル索引・チャンク分割を使わず、抽出したテキストを質問ごとに評価する設計と説明されている。

## 依存関係

- READMEに記載の構成要素はBun、React 19、Vite、Tailwind CSS 4、pdf.js、TypeSafe Jev API。意味検索にはTYPESAFE_API_KEYが必要。

## 実行条件

- README記載の開発起動手順は `bun install`、`.env.example` を `.env.local` にコピーして `TYPESAFE_API_KEY` を設定、続けて `bun run dev`。APIキーはサーバー側プロキシが付与し、JevにはPDFバイト列ではなく抽出済みテキストを送るとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Bunを用意してリポジトリで `bun install` を実行。2. `.env.example` を `.env.local` にコピーし、`TYPESAFE_API_KEY` を設定。3. `bun run dev` で起動。4. サンプルレポートを開き、質問を入力して検索する。

## 変更履歴

- 2027-01-02: 初回登録
