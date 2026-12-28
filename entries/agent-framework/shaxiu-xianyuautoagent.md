---
name: "Xianyu AutoAgent"
genre: "agent-framework"
url: "https://github.com/shaxiu/XianyuAutoAgent"
repo: "shaxiu/XianyuAutoAgent"
license: "GPL-3.0"
stars: 10149
language: "Python"
created: "2025-03-14"
updated: "2026-06-10"
forks: 1754
open_issues: 60
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9953
archived: false
flags: ["unverified"]
risk_notes: "READMEでは市場比較機能は計画中とされています。投稿が述べる自動仕入れや、価格判断の精度・売買成果はREADMEで確認できません。記載された機能・手順の実用性は独立に検証されていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2125395795759214664"]
fetched_at: "2026-12-28T09:34:34.336623+00:00"
---

# Xianyu AutoAgent

## 出来ること

- 公式READMEは、閑魚向けのLLM自動返信、会話履歴をLLMの文脈として使う会話管理、プロンプトとルールによる専門エージェントへの振り分け、段階的な値下げ戦略、ネット検索連携を機能として挙げています。感情分析、市場比較、RAG知識庫強化、Web管理画面は計画中とされています。

## 目的・背景

- READMEでは、閑魚向けのAIによる自動対応システムとして紹介されています。作者は7×24時間の自動対応をうたっていますが、稼働時間や売買成果は独立に確認されていません。

## 依存関係

- READMEの導入手順はPython 3.8以上と`requirements.txt`からの依存インストールを指定しています。個別の依存パッケージ一覧は、提示されたREADME本文にはありません。

## 実行条件

- READMEでは、環境変数としてAPI_KEY、COOKIES_STR、MODEL_BASE_URL、MODEL_NAMEを必須設定とし、通義千問を既定モデルとして記載しています。他のAPIを使う場合はモデルアドレスとモデル名を変更すると説明されています。提示されたREADME本文では、対応APIの一覧や認証条件の詳細は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneしてディレクトリへ移動し、`pip install -r requirements.txt`を実行、`.env`に必須設定を記入した後、`python main.py`を実行する流れです。専門家ごとのプロンプトは`prompts`内のファイルで編集できます。

## 変更履歴

- 2026-12-28: 初回登録
