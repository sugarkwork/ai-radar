---
name: "OpenAI Python API library"
genre: "other"
url: "https://github.com/openai/openai-python"
repo: "openai/openai-python"
license: "Apache-2.0"
stars: 32371
language: "Python"
created: "2020-10-25"
updated: "2026-12-15"
forks: 5627
open_issues: 62
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35856
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/zodchiii/status/2132162330683453734"]
fetched_at: "2026-12-15T06:43:05.733281+00:00"
---

# OpenAI Python API library

## 出来ること

- OpenAI REST APIをPythonアプリケーションから利用するためのSDKです。同期・非同期クライアントを備え、Responses APIによるテキスト生成や画像入力のコード例がREADMEに掲載されています。

## 目的・背景

- OpenAI REST APIへのアクセスをPythonから扱いやすくするライブラリです。

## 依存関係

- READMEでは同期・非同期クライアントがHTTPX2を使用すると説明されています。非同期クライアントでaiohttpを使う場合は、`pip install openai[aiohttp]`で追加インストールし、`DefaultAioHttpClient`を指定する例があります。

## 実行条件

- README記載の対応環境はPython 3.10以降です。API利用例ではOpenAI APIキーを設定します。READMEには、クラウド環境向けのworkload identity認証例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`pip install openai`でインストールし、`OPENAI_API_KEY`を設定してから、Pythonで`OpenAI`を作成し`client.responses.create(...)`を呼び出すものです。

## 変更履歴

- 2026-12-15: 初回登録
