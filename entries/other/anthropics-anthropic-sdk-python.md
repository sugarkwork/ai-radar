---
name: "Anthropic SDK for Python"
genre: "other"
url: "https://github.com/anthropics/anthropic-sdk-python"
repo: "anthropics/anthropic-sdk-python"
license: "Apache-2.0"
stars: 4124
language: "Python"
created: "2023-01-17"
updated: "2026-11-24"
forks: 923
open_issues: 254
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 41260
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Bober_smart/status/2120244596152111206"]
fetched_at: "2026-11-30T08:53:09.298809+00:00"
---

# Anthropic SDK for Python

## 出来ること

- PythonアプリケーションからClaude APIへアクセスできるSDK。READMEの例では`Anthropic`クライアントを作成し、`client.messages.create`でモデル`claude-opus-5-5`にユーザーメッセージを送り、応答内容を表示する。

## 目的・背景

- PythonからClaude APIを利用するためのSDK。詳細なAPIドキュメントへの案内もREADMEにある。

## 依存関係

- READMEに明示された外部依存関係は確認できない。

## 実行条件

- Python 3.10以降が必要。APIキーは`ANTHROPIC_API_KEY`環境変数から取得でき、READMEの例では明示的な指定を省略可能と説明されている。

対応言語: Pythonアプリケーション向けSDKであることは確認できるが、Claude APIの入出力自然言語の対応範囲はREADMEでは確認できない。（出典: https://github.com/anthropics/anthropic-sdk-python）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install anthropic`でインストールし、`ANTHROPIC_API_KEY`を設定する。READMEの例に沿って`Anthropic`クライアントから`messages.create`を呼び出す。

## 変更履歴

- 2026-12-04: 初回登録
