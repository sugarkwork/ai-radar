---
name: "Dexie.js"
genre: "other"
url: "https://github.com/dexie/Dexie.js"
repo: "dexie/Dexie.js"
license: "Apache-2.0"
stars: 14736
language: "TypeScript"
created: "2014-02-26"
updated: "2027-01-01"
forks: 738
open_issues: 613
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 35
size_kb: 73934
archived: false
flags: ["unverified"]
risk_notes: "README記載のブラウザー・Electron・Capacitor対応や利用実績は作者側の説明であり、独立確認していない。実機での再現確認も未実施。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/nagi_aiwatch/status/2138895101825089737"]
fetched_at: "2027-01-02T01:55:02.902872+00:00"
---

# Dexie.js

## 出来ること

- 公式READMEでは、ブラウザー標準のIndexedDBを扱うラッパーライブラリとして説明されている。データベースとストアを定義し、レコードの追加や条件検索を行う例が掲載されている。

## 目的・背景

- READMEは、IndexedDBを使いやすくし、IndexedDB実装のバグを回避して安定した利用体験を提供すると説明している。これらはREADME上の作者側の説明であり、独立した評価ではない。

## 依存関係

- READMEの例では、npmから `dexie` を導入する方法と、unpkgからES moduleまたはレガシー形式のスクリプトを読み込む方法が示されている。React例では `dexie-react-hooks` も読み込んでいる。

## 実行条件

- READMEはブラウザー、Electron、Capacitor、PWAでの利用を説明している。対象環境ごとのバージョン要件や互換性の詳細は、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのvanilla JavaScript例では、`Dexie` を読み込み、`new Dexie('FriendDatabase')` でDBを作成し、`db.version(1).stores({ friends: '++id, age' })` でストアを定義する。`db.friends.add(...)` でレコードを追加し、`where('age').below(30).toArray()` で条件検索する。

## 変更履歴

- 2027-01-02: 初回登録
