---
name: "Customer Service Agents Demo"
genre: "agent-framework"
url: "https://github.com/openai/openai-cs-agents-demo"
flags: ["unverified"]
risk_notes: "デモには模擬旅程が使われる。実際の航空会社の予約・補償システムとの接続はREADMEでは確認できない。"
repo: "openai/openai-cs-agents-demo"
stars: 6643
forks: 1045
open_issues: 30
size_kb: 25299
language: "Python"
created: "2025-06-14"
updated: "2025-12-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134559931152163048"]
fetched_at: "2026-12-21T07:10:03.481270+00:00"
---

# Customer Service Agents Demo

## 出来ること

- OpenAI Agents SDKを使った航空会社向けカスタマーサービスのデモ。問い合わせの振り分け、便情報、予約・キャンセル、座席・特別サービス、FAQ、返金・補償を担当するエージェントを含む。Next.jsの画面でチャットとエージェントの処理過程を表示する。READMEでは関連性・脱獄ガードレールの発動例も紹介している。

## 目的・背景

- Pythonバックエンドでエージェントの連携を制御し、ChatKitを使うNext.js UIで可視化する。模擬旅程を使い、座席変更や欠航時の再予約などの連携を示す。プロンプト、ガードレール、ツールを変更して別の業務フローを試せると作者は説明している。

## 依存関係

- Python、OpenAI Agents SDK、Next.js、ChatKit、npm。バックエンドの依存パッケージはrequirements.txtから導入する。READMEの.env利用手順ではpython-dotenvが追加で必要。

## 実行条件

- OpenAI APIキーをOPENAI_API_KEYとして設定する。バックエンド単独起動とUI・バックエンド同時起動を選べる。READMEの仮想環境有効化手順はUnix系シェル向け。PythonとNode.jsの必要バージョン、Windows固有の手順はREADMEに明記されていない。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `export OPENAI_API_KEY=your_api_key` でキーを設定する。
2. `cd python-backend`、`python -m venv .venv`、`source .venv/bin/activate`、`pip install -r requirements.txt` を順に実行する。
3. リポジトリ直下から `cd ui`、`npm install` を実行する。
4. 同じuiディレクトリで `npm run dev` を実行する。READMEによるとバックエンドも起動する。
5. バックエンドだけを使う場合はpython-backendで `python -m uvicorn main:app --reload --port 8000` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
