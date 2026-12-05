---
name: "Headroom"
genre: "coding-agent"
url: "https://github.com/headroomlabs-ai/headroom"
repo: "headroomlabs-ai/headroom"
license: "Apache-2.0"
stars: 80689
language: "Python"
created: "2026-01-07"
updated: "2026-11-24"
forks: 6326
open_issues: 363
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 108704
archived: false
flags: ["unverified"]
risk_notes: "READMEの圧縮率や同等の回答などの効果は配布者による報告であり、独立した実測は確認していない。README抜粋が途中で終わっているため、末尾の説明は確認できていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2124713192081494242"]
fetched_at: "2026-11-24T06:26:38.406900+00:00"
---

# Headroom

> 出典の確認日時: 2026-11-24 06:26 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- AIエージェントやアプリがLLMへ送るツール出力、ログ、RAGチャンク、ファイル、会話履歴を圧縮する。Python/TypeScriptライブラリ、ローカルプロキシ、コーディングエージェント向けラッパー、MCPサーバーを提供するとREADMEに記載。元データをローカルに保存し、必要に応じて取得するCCRや、複数エージェント間の共有メモリ機能も説明されている。

## 目的・背景

- LLMへ送る入力トークンを減らすためのコンテキスト圧縮レイヤーとして紹介されている。READMEは4つのエージェント利用シナリオで入力トークンを21〜57%削減したなどと報告するが、これは配布者の記載であり独立検証ではない。

## 依存関係

- README記載の導入方法はPython版が `pip install headroom-ai`、全機能付きが `pip install "headroom-ai[all]"`、TypeScript SDKが `npm install headroom-ai`。コーディングエージェント用にはPython 3.13を指定した `uv tool install --python 3.13 "headroom-ai[all]"` の例がある。これらは導入例であり、全機能の依存関係一覧は確認できていない。

## 実行条件

- READMEによるとPythonのインプロセス利用はAPIキーやモデルのダウンロードなしで実行でき、`HEADROOM_OFFLINE=1` でネットワーク接続なしの実行を指定できる。エージェントラッパーは `headroom wrap claude` などで起動する。動作環境の網羅的な要件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `pip install headroom-ai` の後、`from headroom import compress` として `compress(messages, model="gpt-4o")` を呼び、返された `result.messages` をLLMクライアントへ渡す。コーディングエージェント向けには `uv tool install --python 3.13 "headroom-ai[all]"` の後に `headroom wrap claude` を実行する例がある。

## 変更履歴

- 2026-12-05: 初回登録
