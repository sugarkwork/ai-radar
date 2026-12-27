---
name: "Pts"
genre: "other"
url: "https://github.com/williamngan/pts"
repo: "williamngan/pts"
license: "Apache-2.0"
stars: 5391
language: "TypeScript"
created: "2017-03-24"
updated: "2026-12-16"
forks: 186
open_issues: 23
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 25536
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124759855714230493"]
fetched_at: "2026-12-27T08:59:09.413400+00:00"
---

# Pts

## 出来ること

- TypeScriptとJavaScriptで可視化やクリエイティブコーディングを行うライブラリ。公式READMEは利用方法として、ブラウザのclassic script、npmパッケージ経由のESMおよびCommonJS互換エントリを案内しています。

## 目的・背景

- 公式READMEでは、可視化とクリエイティブコーディング向けのライブラリと説明されています。

## 依存関係

- 利用者向けの依存条件はREADMEに明記されていません。開発環境ではpnpmコマンドを案内し、開発環境のNode条件を記載しています。

## 実行条件

- 開発環境はNode 24.18以降のNode 24系を維持対象とし、公開ライブラリは現行のNode 20および22でも実行確認するとREADMEにあります。これはREADME記載のプロジェクト情報であり、ここで独立に実行確認したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmパッケージとして使う場合は `npm install pts` を実行し、JavaScriptから `import { CanvasSpace, Group, Line, Pt } from "pts";` のように読み込みます。ブラウザのclassic scriptでは `pts.js` または `pts.min.js` を読み込み、`globalThis.Pts` 経由で利用します。詳細なガイドとデモはREADMEから公式サイトに案内されています。

## 変更履歴

- 2026-12-27: 初回登録
