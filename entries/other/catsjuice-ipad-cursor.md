---
name: "ipad-cursor"
genre: "other"
url: "https://github.com/CatsJuice/ipad-cursor"
repo: "CatsJuice/ipad-cursor"
license: "MIT"
stars: 461
language: "TypeScript"
created: "2023-07-05"
updated: "2025-01-20"
forks: 13
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9890
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:50:16.192771+00:00"
---

# ipad-cursor

## 出来ること

- Webページ上で、通常・テキスト・ブロック向けのカスタムカーソルを表示できます。READMEでは、要素にdata-cursor属性を付け、initCursor()を呼び出す基本手順を案内しています。

## 目的・背景

- READMEは、ブラウザー上でiPad風のマウス効果を実現し、各種フレームワークで利用できるライブラリと説明しています。

## 依存関係

- READMEに個別の依存関係一覧はありません。npm経由ではipad-cursorパッケージをインストールして利用します。

## 実行条件

- npmから利用する方法と、ESMモジュールのみ対応と記載されたCDN利用方法があります。CDN例ではDOM読み込み後にinitCursor()を呼びます。DOM更新後にカーソル対象を再走査する場合はupdateCursor()を呼ぶ必要があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install ipad-cursor --saveで導入し、対象要素にdata-cursor="text"またはdata-cursor="block"を付けます。DOM読み込み後に、パッケージからinitCursorをimportして呼び出します。

## 変更履歴

- 2026-12-24: 初回登録
