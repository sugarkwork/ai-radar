---
name: "Hacker News API"
genre: "other"
url: "https://github.com/HackerNews/API"
repo: "HackerNews/API"
license: "MIT"
stars: 13535
language: "unknown"
created: "2014-10-02"
updated: "2025-01-01"
forks: 774
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 62
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AIExplorerTim/status/2138808933393551851"]
fetched_at: "2027-01-02T11:18:31.319939+00:00"
---

# Hacker News API

## 出来ること

- Hacker Newsの公開データをFirebase経由でほぼリアルタイムに取得できる。v0 APIではストーリー、コメント、求人、Ask HN、投票などをitemとして扱い、ユーザー情報も取得できる。

## 目的・背景

- 公開READMEによると、Firebaseとの提携でHacker Newsの公開データを提供する。READMEはAPIをメモリ上のデータ構造に近い形式で公開したため、コメント数の集計や子項目の取得にはツリーをたどる必要があるなど、ネットワーク利用時に扱いづらい設計上の特徴があると説明している。

## 依存関係

- READMEはFirebaseクライアントライブラリの利用を推奨している。特定の言語やSDKを必須とはしていない。

## 実行条件

- READMEに記載されたv0のベースURIは https://hacker-news.firebaseio.com/v0/ 。READMEには現時点でレート制限なしとある。変更に備え、クライアントは未知の追加フィールドを無視し、既存フィールドの変更や削除に備えるよう説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のエンドポイント形式で取得する。アイテムは `/v0/item/<id>.json`、ユーザーは `/v0/user/<username>.json`。例としてREADMEは `https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty` と `https://hacker-news.firebaseio.com/v0/user/jl.json?print=pretty` を示す。

## 変更履歴

- 2027-01-02: 初回登録
