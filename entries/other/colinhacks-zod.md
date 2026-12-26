---
name: "Zod"
genre: "other"
url: "https://github.com/colinhacks/zod"
repo: "colinhacks/zod"
license: "MIT"
stars: 44711
language: "TypeScript"
created: "2020-03-07"
updated: "2026-12-23"
forks: 2515
open_issues: 178
commits_30d: 24
commit_cadence: "daily"
commits_90d: 75
size_kb: 27400
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136684964125241642"]
fetched_at: "2026-12-26T10:11:49.650147+00:00"
---

# Zod

## 出来ること

- TypeScript向けのスキーマ検証ライブラリ。スキーマを定義し、入力データを検証して型付きの結果を得られる。READMEには、オブジェクトのスキーマ定義、`.parse()`による検証、`.safeParse()`による結果処理、型推論の例がある。

## 目的・背景

- READMEでは、信頼できない入力データをスキーマで検証し、検証済みの型付きデータとして扱う用途を説明している。

## 依存関係

- READMEは外部依存関係がないと記載している。

## 実行条件

- README記載ではTypeScriptとプレーンなJavaScriptに対応し、Node.jsと現代的なブラウザーで動作する。インストール例は`npm install zod`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install zod`でインストールする。
2. `import * as z from "zod"`で読み込む。
3. `z.object({ name: z.string() })`のようにスキーマを定義する。
4. `schema.parse(input)`で入力を検証する。エラーを戻り値で扱う場合は`schema.safeParse(input)`を使う。非同期refinementやtransformを含むスキーマではREADMEの注意に従い`parseAsync()`または`safeParseAsync()`を使う。

## 変更履歴

- 2026-12-26: 初回登録
