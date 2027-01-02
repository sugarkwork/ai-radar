---
name: "Hyperliquid Python SDK"
genre: "finance-quant"
url: "https://github.com/hyperliquid-dex/hyperliquid-python-sdk"
repo: "hyperliquid-dex/hyperliquid-python-sdk"
license: "MIT"
stars: 1969
language: "Python"
created: "2023-03-30"
updated: "2026-12-04"
forks: 608
open_issues: 142
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 708
archived: false
flags: ["unverified"]
risk_notes: "READMEにはexamples/config.jsonへ秘密鍵を設定する手順がある。秘密鍵の管理方法や実運用時の安全性はREADMEの記載だけでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139273741125276008"]
fetched_at: "2027-01-02T14:26:14.102292+00:00"
---

# Hyperliquid Python SDK

## 出来ること

- Hyperliquid APIをPythonから利用するSDK。READMEは市場・ユーザー情報の取得例と、注文例を含むexamplesへの案内を掲載している。

## 目的・背景

- READMEの説明では、Hyperliquid APIを使ったPython取引向けのSDK。

## 依存関係

- 利用者向けの実行依存関係はREADMEに記載なし。開発ではPoetryを使い、Python 3.10を要求すると記載されている。

## 実行条件

- Pythonから利用する。READMEの例ではテストネットAPI URLを指定してInfoを初期化する。注文例を実行する手順ではexamples/config.jsonの設定が案内され、公開鍵と秘密鍵を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は `pip install hyperliquid-python-sdk`。利用例では `Info(constants.TESTNET_API_URL, skip_ws=True)` を初期化し、`user_state` でユーザー情報を取得する。注文例を実行する場合は、READMEの案内に従い設定ファイルを用意してからexamplesを実行する。

## 変更履歴

- 2027-01-02: 初回登録
