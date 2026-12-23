---
name: "xAI Python SDK"
genre: "other"
url: "https://github.com/xai-org/xai-sdk-python"
flags: ["unverified"]
risk_notes: "APIの料金・利用上限は添付READMEでは不明。金融予測や取引機能はREADMEで確認できない。"
repo: "xai-org/xai-sdk-python"
stars: 687
forks: 256
open_issues: 99
size_kb: 1120
language: "Python"
created: "2025-06-09"
updated: "2026-10-30"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:03:01.277299+00:00"
---

# xAI Python SDK

## 出来ること

- xAI APIへの同期・非同期接続、会話履歴の管理、ストリーミング、画像解析、動画生成・編集・延長を扱う。公式READMEに使用例がある。

## 目的・背景

- xAIのAPIをPythonから操作するための公式SDK。元投稿では金融研究の構成要素として紹介されているが、READMEに金融専用機能の説明はない。

## 依存関係

- Python 3.10以上。SDKはgRPCベース。`.env`から読み込む例ではpython-dotenvを使用する。

## 実行条件

- Python 3.10以上とxAI APIキー。既定では環境変数XAI_API_KEYを参照する。READMEではOSの制限を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install xai-sdk` を実行する。
2. `XAI_API_KEY` を環境変数に設定する。
3. `from xai_sdk import Client` で読み込み、`client = Client()` で接続クライアントを作成する。
4. `client.chat.create(model="grok-4.6")` でチャットを作成し、`xai_sdk.chat.user` で入力を追加して `chat.sample()` を呼ぶ。

## 変更履歴

- 2026-12-23: 初回登録
