---
name: "Walzer"
genre: "other"
url: "https://github.com/DominikScholz/walzer"
flags: ["unverified"]
risk_notes: "READMEでは初期段階のプロジェクトとされ、言語仕様や記法は変更される可能性がある。利用時は対象バージョンの最新APIドキュメントを参照すること。"
repo: "DominikScholz/walzer"
stars: 978
forks: 83
open_issues: 12
size_kb: 22160
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Ryrenz/status/2134590889011884214"]
fetched_at: "2026-12-21T03:04:14.103689+00:00"
---

# Walzer

## 出来ること

- JavaScriptの短い記法で曲を作成し、ブラウザーエディターで編集・再生できる。曲はJSONスコアにコンパイルされ、WASMエンジンを使うブラウザーやRust・Cのネイティブ環境で再生できる。コマンドラインからWAVにレンダリングする手順もREADMEに記載されている。これらはREADMEの説明であり、この確認では実機動作を検証していない。

## 目的・背景

- READMEは、アプリに大きな音声ファイルや標準MIDI音源を組み込む以外の選択肢として、テキストで記述した曲を小型エンジンで実行時にレンダリングすることを掲げる。エージェントが曲を記述・検査しやすい設計だと作者は説明している。

## 依存関係

- README記載のエディター起動手順ではNode.js 22.12以降が必要。Rustはエンジンの変更またはネイティブエンジンの利用時に必要で、WASMビルドはリポジトリに含まれるとされている。

## 実行条件

- READMEの手順はリポジトリを取得した作業ディレクトリで `npm ci`、続けて `npm run dev` を実行し、表示されたローカルエディターを開くもの。曲の再生はエディター上で例を選択してPlayを押すと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリへの組み込み例では `npm install walzerjs` の後、`walzerjs` から `song`、`note`、`sound` などをimportして曲を定義する。エディターを試す場合はNode.js 22.12以降で `npm ci`、`npm run dev` を実行する。記法は実験的で変更されうるため、使用バージョンの `docs/API.md` を参照する。

## 変更履歴

- 2026-12-21: 初回登録
