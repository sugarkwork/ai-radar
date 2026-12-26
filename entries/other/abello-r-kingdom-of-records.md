---
name: "Kingdom of Records"
genre: "other"
url: "https://github.com/abello-r/kingdom-of-records"
repo: "abello-r/kingdom-of-records"
license: "unknown"
stars: 13
language: "TypeScript"
created: "2026-11-20"
updated: "2026-12-03"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 91
size_kb: 19134
archived: false
flags: ["unverified"]
risk_notes: "READMEではゲームのコード・ストーリー・文章を© Alexander Bello、All rights reservedとしています。第三者素材には個別のライセンス条件があります。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132392650489888961"]
fetched_at: "2026-12-26T18:31:08.773687+00:00"
---

# Kingdom of Records

## 出来ること

- SQLの基本を学ぶピクセルアートのブラウザーゲーム。15レベル・3ステージで、SELECT、WHERE、集計、JOIN、サブクエリなどを扱う。SQLiteをブラウザー内で実行し、各レベルにヒントとSQLの式・例を示すスペルブックがある。

## 目的・背景

- 物語と課題を通じてSQLを練習する。READMEによると、回答はレベルごとの解答と照合され、隠しデータのバリエーションでも確認されるため、固定値を使った回答は通らない設計。

## 依存関係

- Vite、TypeScript、sql.js（SQLiteのWebAssembly版）、CodeMirror 6を使用。READMEではUIフレームワークなしと説明。

## 実行条件

- ローカル実行にはNode.js 20.19以上とnpmが必要。README記載の手順は `npm install` の後に `npm run dev`。ブラウザー版はアカウント、サーバー、インストール不要とREADMEに記載。

対応言語: ゲームの言語はスペイン語、英語、フランス語。（出典: https://github.com/abello-r/kingdom-of-records）
日本語対応: READMEに記載されたゲーム言語はスペイン語、英語、フランス語。日本語対応の記載は確認できないため、日本語対応の有無は不明。（出典: https://github.com/abello-r/kingdom-of-records）

## 最短手順

- ブラウザー版を開き、タイトル画面で「Open the Registry」を選ぶ。左ページの課題とテーブル・カラム一覧を読み、右側のエディターにSQLを書いて「Cast spell」を押す（Ctrl+Enter、MacではCmd+Enterでも実行）。詰まった場合は各レベルのヒントを使う。

## 変更履歴

- 2026-12-26: 初回登録
