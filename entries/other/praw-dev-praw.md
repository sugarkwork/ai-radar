---
name: "PRAW"
genre: "other"
url: "https://github.com/praw-dev/praw"
repo: "praw-dev/praw"
stars: 4315
forks: 503
open_issues: 3
size_kb: 68777
language: "Python"
created: "2010-08-19"
updated: "2026-12-22"
archived: false
license: "BSD-2-Clause"
commits_30d: 10
commits_90d: 74
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135512205659402247"]
fetched_at: "2026-12-23T12:10:57.626274+00:00"
---

# PRAW

## 出来ること

- READMEによると、Redditの投稿一覧、スコア、モデレーター一覧の取得や、投稿・返信が可能。

## 目的・背景

- Reddit APIへのアクセスを簡素化するPythonラッパー。READMEではAPIルールへの対応を内部で行うと説明している。

## 依存関係

- Python 3.10以降。インストールにはuvまたはpipを使用できる。非同期環境ではREADMEはAsync PRAWを推奨している。

## 実行条件

- READMEのQuickstartはscript型OAuthアプリの認証情報を前提とする。client_id、client_secret、username、password、user_agentを指定する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install praw` で導入する。READMEの認証例に従い `praw.Reddit` を初期化する。`for submission in reddit.front.hot(limit=256):` で一覧を走査し、`print(submission.score)` でスコアを表示する。

## 変更履歴

- 2026-12-23: 初回登録
