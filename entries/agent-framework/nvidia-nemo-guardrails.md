---
name: "NVIDIA NeMo Guardrails"
genre: "agent-framework"
url: "https://github.com/NVIDIA-NeMo/Guardrails"
repo: "NVIDIA-NeMo/Guardrails"
license: "unknown"
stars: 7789
language: "Python"
created: "2023-04-18"
updated: "2026-12-22"
forks: 976
open_issues: 337
commits_30d: 31
commit_cadence: "daily"
commits_90d: 100
size_kb: 159106
archived: false
flags: ["unverified"]
risk_notes: "READMEの提供内容に基づく登録です。設定したルール、モデル、サービスにより遅延が変わり、railの対応範囲はengineとintegrationによって異なります。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136690469140648248"]
fetched_at: "2026-12-26T15:14:04.870256+00:00"
---

# NVIDIA NeMo Guardrails

## 出来ること

- LLMやエージェントアプリケーションに、設定可能な安全性・セキュリティチェックを適用する。アプリ側からモデル・ツール呼び出しを行い、必要な時点でprompt、モデル応答、ツール呼び出し、ツール結果をチェックして結果をアプリ側で処理する方式と、ライブラリ経由で入力・出力チェック付きの応答を生成する方式がある。RAGでは取得内容の機微情報検出・マスキングや、回答の根拠確認に利用できる。Gatewayは対応するOpenAI Chat Completions/Responses形式のリクエスト・応答にチェックを適用する。

## 目的・背景

- エージェントがコマンド実行、API呼び出し、データ照会、Web閲覧を行うアプリケーションで、モデルとのやり取りやツール利用にポリシーを設けるためのライブラリ。READMEは、低遅延のローカルルールと、jailbreak・prompt injection・危険なツール呼び出しを検査するモデルベースのチェックを組み合わせられると説明している。チェック結果を使って継続可否を決めるのはアプリケーションまたはagent harness。

## 依存関係

- Pythonパッケージ `nemoguardrails`。READMEは追加の任意パッケージとセットアップについてInstallation Guideを参照するよう案内している。

## 実行条件

- README記載の必要Python版は3.11〜3.13。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install nemoguardrails` でインストールする。2. 設定ファイルに適用するrails、モデル、promptを定義する。3. Pythonアプリ内またはサーバーとして実行する。アプリ側でチェックする場合は `check_async()`、応答生成を通す場合は `generate_async()` または `stream_async()` を使う。ツール実行前にtool callを、モデルへ返す前にtool resultをチェックし、ブロック・変更された内容をアプリ側で処理する。READMEは新規連携では `Guardrails` の利用を案内し、version 0.25.0で `LLMRails` が非推奨になったと記載している。

## 変更履歴

- 2026-12-26: 初回登録
