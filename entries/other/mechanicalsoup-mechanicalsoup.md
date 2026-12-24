---
name: "MechanicalSoup"
genre: "other"
url: "https://github.com/MechanicalSoup/MechanicalSoup"
repo: "MechanicalSoup/MechanicalSoup"
license: "MIT"
stars: 4899
language: "Python"
created: "2014-05-26"
updated: "2026-10-07"
forks: 414
open_issues: 47
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 778
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:22:02.944234+00:00"
---

# MechanicalSoup

## 出来ること

- PythonライブラリとしてWebサイトとのやり取りを自動化します。Cookieを保存・送信し、リダイレクトを追い、リンクの追跡やフォーム送信ができます。JavaScriptは実行しません。

## 目的・背景

- Mechanizeに似たAPIを提供するライブラリとして作られ、HTTPセッションにRequests、文書のナビゲーションにBeautifulSoupを利用するとREADMEに記載されています。

## 依存関係

- READMEはRequestsをHTTPセッション、BeautifulSoupを文書ナビゲーションに使う構成と説明しています。

## 実行条件

- Python向けです。READMEはPyPy3もサポートし、テスト対象としていると記載しています。対応するPythonの具体的なバージョン範囲は、添付README本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール例は `pip install MechanicalSoup` です。使用例では `StatefulBrowser` を作成してページを開き、`select_form` でフォームを選び、入力値を設定して `submit_selected()` を呼び出しています。

## 変更履歴

- 2026-12-24: 初回登録
