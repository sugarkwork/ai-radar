---
name: "Scweet"
genre: "other"
url: "https://github.com/Altimis/Scweet"
repo: "Altimis/Scweet"
license: "MIT"
stars: 1675
language: "Python"
created: "2020-12-14"
updated: "2026-12-02"
forks: 291
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 76
size_kb: 35307
archived: false
flags: ["unverified"]
risk_notes: "READMEには「without the official API」とあるが、X側の利用条件との適合性、記載の各機能・上限の現行動作、実用性は独立確認していない。自ホスト実行ではXアカウントと認証トークンが必要。ホスト版の料金・利用条件はREADMEだけでは詳細不明。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2128781372731146712"]
fetched_at: "2026-12-05T10:23:56.110172+00:00"
---

# Scweet

## 出来ること

- READMEによると、X（Twitter）のキーワード等による投稿検索、プロフィールの投稿一覧、投稿ID検索と返信・リポストしたアカウントの取得、フォロワー／フォロー一覧、プロフィール情報、ユーザー検索、トレンド取得に対応するとされる。取得結果の保存形式としてJSON、CSV、XLSXを挙げる機能はApifyホスト版の説明。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- 公式APIを使わずにXの投稿やアカウント情報を収集する用途としてREADMEが説明している。ホスト版（Apify）と、自分でアカウントやプロキシを管理するセルフホスト版を案内している。

## 依存関係

- READMEのPython手順は `pip install -U Scweet`。詳細な依存パッケージ一覧は添付READMEの範囲では確認できない。

## 実行条件

- セルフホスト版はPythonライブラリまたはCLIで実行し、README記載の初回手順ではXの `auth_token` が必要。大量取得にはプロキシ利用を推奨するとREADMEは説明している。小規模実行ではプロキシは任意とされる。ホスト版はApify上で利用可能と案内され、無料枠の記載があるが、料金や利用条件の詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`pip install -U Scweet` で導入し、Xにログイン後、ブラウザーのDevTools（F12）から Application → Cookies → `https://x.com` を開いて `auth_token` の値を取得する。Pythonで `from Scweet import Scweet`、`s = Scweet(auth_token="取得した値")` とし、`tweets = s.search("bitcoin", limit=100)` のように検索する。認証情報の取得・利用を含む手順であり、実行や動作は検証していない。

## 変更履歴

- 2026-12-05: 初回登録
