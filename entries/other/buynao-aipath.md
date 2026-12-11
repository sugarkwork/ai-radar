---
name: "AI 通识课 · AI Essentials"
genre: "other"
url: "https://github.com/buynao/aipath"
repo: "buynao/aipath"
license: "unknown"
stars: 553
language: "JavaScript"
created: "2026-06-12"
updated: "2026-07-02"
forks: 64
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9581
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と作者による検証報告を記載。独立した動作確認は未実施。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/Ryrenz/status/2121213746714390579"]
fetched_at: "2026-12-11T05:39:37.863109+00:00"
---

# AI 通识课 · AI Essentials

## 出来ること

- AIの基礎から大規模言語モデル、RAG、Function Calling、Agentまでを扱う6段階・30レッスンの講座。READMEによると、各レッスンに概念説明、対話型デモ、よくある誤解、練習問題があり、最終段階ではLLM APIの利用、Ollamaでのローカル実行、RAG構築を扱う。

## 目的・背景

- READMEは、数式や専門用語を前面に出さず、視覚化と操作可能なデモを通じて初心者がAIの基本原理を学び、最後に動作するAIアプリを作れるようにする講座と説明している。

## 依存関係

- READMEのプロジェクト構成ではViteとReactを使用し、可視化にThree.js、Recharts、Canvas、SVGを挙げている。詳しい依存バージョンは提示されたREADME本文から確認できない。

## 実行条件

- README記載のローカル開発手順はnpm installで依存関係を導入し、npm run devで開発サーバーを起動する。npm run buildでdist/へ本番ビルド、npm run previewでビルドをプレビューする。Node.jsの必要バージョンなどの実行条件は確認できない。

対応言語: 講座本文・対話型デモ・クイズは中国語と英語に対応。（出典: https://github.com/buynao/aipath）
日本語対応: 講座の本文・デモ・クイズについて日本語対応はREADMEで確認できず、不明。（出典: https://github.com/buynao/aipath）

## 最短手順

- リポジトリを取得した後、プロジェクトディレクトリで `npm install`、続けて `npm run dev` を実行する。READMEはこれを依存関係の導入とホットリロード対応の開発サーバー起動手順として示している。

## 変更履歴

- 2026-12-11: 初回登録
