---
name: "Kill My Idea"
genre: "eval"
url: "https://github.com/monteduro/killmyidea"
repo: "monteduro/killmyidea"
license: "MIT"
stars: 284
language: "TypeScript"
created: "2026-09-17"
updated: "2026-11-04"
forks: 33
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 331
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138628996002726078"]
fetched_at: "2026-12-31T17:11:45.231568+00:00"
---

# Kill My Idea

## 出来ること

- アイデアを入力し、TypeSafe Jevに10問を並列で問い合わせます。8項目の得点から重み付き平均を計算し、理解度ゲートを通してKILL・FIX・SHIPを表示します。結果にはJevの生回答、確信度、平均、判定、遅延、トークン使用量を確認できるパネルがあります。これらはREADMEの説明で、判定精度や起業成果を独立に検証したものではありません。

## 目的・背景

- 起業アイデアを評価し、改善または実行の判断材料を提示するツールです。READMEでは、生成LLMを使わず、TypeSafe Jevへの1回のリクエストで10問を並列に尋ねる構成と説明しています。

## 依存関係

- npmで依存関係をインストールし、評価にはTypeSafe JevのAPIキーを設定します。評価履歴は既定でSQLiteに保存されます。READMEに個別のnpm依存パッケージ一覧はありません。

## 実行条件

- READMEの手順は、`npm install`後に`.env`へ`TYPESAFE_API_KEY`を設定し、`npm run dev`で起動するものです。キーなしのUI作業には`TYPESAFE_MOCK=1`を使えますが、READMEによれば本番環境では無視されます。必要なNode.js/npmのバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install`を実行します。
2. `.env.example`を`.env`へコピーし、`TYPESAFE_API_KEY`を設定します。
3. `npm run dev`で起動し、アイデアを入力して評価します。

## 変更履歴

- 2026-12-31: 初回登録
