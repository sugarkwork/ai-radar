---
name: "Harken"
genre: "other"
url: "https://github.com/VladUZH/harken"
repo: "VladUZH/harken"
stars: 61
forks: 25
open_issues: 1
size_kb: 6358
language: "Python"
created: "2026-06-27"
updated: "2026-07-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135512205659402247"]
fetched_at: "2026-12-23T12:10:44.279704+00:00"
---

# Harken

## 出来ること

- READMEによると、Hacker News、Reddit、Mastodon、Bluesky、Stack Overflow、RSS、X、YouTubeの投稿をキーワードで収集し、感情分析とテーマ分類を行う。結果はSQLiteに保存され、ローカルのWeb画面とCLIで閲覧できる。初期設定ではHacker NewsとBlueskyを利用する。任意でLLMによるテーマ名の生成や通知を設定できる。

## 目的・背景

- ブランドや製品に関する会話を継続的に追跡し、利用者の反応や繰り返し登場する話題を把握するためのツール。READMEでは辞書ベースの感情分析と共通語によるクラスタリングを説明している。

## 依存関係

- Python 3.10以上が必要。READMEの導入例はuvを使用し、pipも利用可能としている。LLM連携は任意で、Anthropic、OpenAI、Ollamaを選択できる。

## 実行条件

- READMEではデモと既定の収集元にアカウントやAPIキーは不要とされる。追加の収集元は設定が必要。定期実行にはwatchを使用できる。通知にはWebhookまたはSMTPの設定が必要。複数ユーザー向けのアカウント認証は任意で有効化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
git clone https://github.com/VladUZH/harken
cd harken
uv venv && uv pip install -e .
harken demo
```
実際のキーワードを追跡する場合は以下を実行する。
```bash
harken track "your-product"
harken serve
```
定期収集には `harken watch "your-product" --every 900` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
