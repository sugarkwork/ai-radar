---
name: "remove-accents"
genre: "other"
url: "https://github.com/tyxla/remove-accents"
repo: "tyxla/remove-accents"
license: "MIT"
stars: 170
language: "JavaScript"
created: "2015-12-07"
updated: "2025-07-21"
forks: 34
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:44:30.001969+00:00"
---

# remove-accents

## 出来ること

- 文字列内のアクセント付き文字を、対応するアクセントなしASCII文字に変換します。アクセント付き文字の有無を判定する`has`メソッドと、変換関数の別名である`remove`メソッドもREADMEに記載されています。

## 目的・背景

- アクセント付き文字をアクセントなしASCII文字へ変換するための、使いやすい方法としてREADMEで紹介されています。

## 依存関係

- READMEには依存関係の説明はありません。

## 実行条件

- JavaScript向けパッケージです。READMEにはnpmでの導入例とES Modules、CommonJSの呼び出し例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install remove-accents`で導入し、`import removeAccents from 'remove-accents'`または`const removeAccents = require('remove-accents')`で読み込みます。`removeAccents('ÀÁÂÃÄÅ')`の例では`AAAAAA`が返ります。

## 変更履歴

- 2026-12-20: 初回登録
