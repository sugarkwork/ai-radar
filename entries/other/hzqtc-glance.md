---
name: "Glance"
genre: "other"
url: "https://github.com/hzqtc/glance"
repo: "hzqtc/glance"
license: "unknown"
stars: 114
language: "TypeScript"
created: "2026-11-21"
updated: "2026-12-14"
forks: 50
open_issues: 1
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 21929
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できず、利用条件は不明。投稿にある台風追跡は添付READMEで確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2132093656903684408"]
fetched_at: "2026-12-26T23:53:12.307411+00:00"
---

# Glance

## 出来ること

- iPad mini 2（iOS 12.5.7、横向き1024×768）向けの常時表示ダッシュボード。天気、株価、カレンダー、昼夜マップ、RSSニュース、写真表示を備える。World画面にはISS軌道と地震表示の説明がある。Gemini APIキーを設定すると、ニュースのAI要約を有効化できる。

## 目的・背景

- 旧型iPad miniを含むiPadやデスクトップ向けの、個人用アンビエント壁掛けダッシュボードとしてREADMEで紹介されている。

## 依存関係

- ローカル構成の前提はNode.js 18以上とGo 1.23以上。フロントエンドの依存関係はnpmでインストールする。

## 実行条件

- ローカルLAN上でホストする方法とVercelに配置する方法が記載されている。天気・株価・WorldデータはAPIキーなしで利用でき、カレンダー、写真、ニュース、AI要約は環境変数による任意設定。VercelではGLANCE_PASSCODEとGLANCE_SESSION_SECRETが必須とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルではリポジトリを取得してnpm installを実行し、npm run dev:apiでGo APIを起動する。日常表示向けには別ターミナルでnpm run build && npm run previewを実行し、iPadからLAN内の4173番ポートにアクセスする。個人用フィードやGemini要約は必要に応じて.env.localに設定する。

## 変更履歴

- 2026-12-27: 初回登録
