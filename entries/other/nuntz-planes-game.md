---
name: "Azure Air Club"
genre: "other"
url: "https://github.com/nuntz/planes-game"
repo: "nuntz/planes-game"
license: "Apache-2.0"
stars: 1
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8530
archived: false
flags: ["unverified"]
risk_notes: "投稿で紹介された16作品や、course.ts の GRAVITY 変更例とこのリポジトリの関連は確認できていない。READMEに記載された実行手順・機能は独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:16:09.129445+00:00"
---

# Azure Air Club

## 出来ること

- READMEによると、9つの島・諸島を飛ぶ1人用アーケード飛行ゲーム。飛行、滑走路訪問、他機への接近で機体を集める。飛行学校、フリーフライト、チャレンジ、配達などのモードが記載されている。

## 目的・背景

- READMEはAzure Air Clubを、飛行や収集、レッスンを楽しむゲームとして説明している。投稿のまとめに含まれる作品かどうかは確認できない。

## 依存関係

- ローカル開発にはNode.js 22.12以上が必要。依存パッケージは `npm ci` で導入する手順。

## 実行条件

- README記載では、WebGL 2対応ブラウザーでプレイ可能。`npm run build` で静的サイトとオフライン対応の単一HTMLファイルを生成できる。単一HTMLファイルはオフラインで動作するとREADMEに記載されている。

対応言語: ゲームUIの対応言語は英語・フランス語・スペイン語。ブラウザーの優先言語に従い、その他の言語では英語にする。（出典: https://github.com/nuntz/planes-game）
日本語対応: 日本語UI対応はREADMEに記載なし。対応・非対応は確認できない。（出典: https://github.com/nuntz/planes-game）

## 最短手順

- Node.js 22.12以上を用意し、リポジトリで `npm ci`、続けて `npm run dev` を実行する。ビルドする場合は `npm run build`。

## 変更履歴

- 2026-12-31: 初回登録
