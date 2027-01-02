---
name: "Scope Recall"
genre: "rag"
url: "https://github.com/scope-recall/scope-recall-hermes"
repo: "scope-recall/scope-recall-hermes"
license: "MIT"
stars: 552
language: "Python"
created: "2026-05-15"
updated: "2027-01-01"
forks: 55
open_issues: 11
commits_30d: 21
commit_cadence: "daily"
commits_90d: 100
size_kb: 23005
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク結果は作者側の報告で、独立した実測としては確認していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2139210181976244393"]
fetched_at: "2027-01-02T06:15:53.715738+00:00"
---

# Scope Recall

## 出来ること

- ローカルSQLiteに会話由来の記憶を保存し、出典の参照情報を付けて検索・提示する長期記憶ツールです。READMEではHermes、Codex、Claude Codeなど8ホストへの接続と、単一または共有ストアの利用を説明しています。

## 目的・背景

- 記憶の出典を追跡できるようにし、古い情報の更新やプロジェクト・利用範囲の分離を扱うことを目的としています。ベクトル検索とローカルONNX再ランキングは任意機能として記載されています。

## 依存関係

- 基本導入はPythonパッケージ `hermes-scope-recall[codex]`。ローカルONNX再ランキングを使う場合は `hermes-scope-recall[codex,rerank-onnx]` を指定します。

## 実行条件

- 公式README記載の要件はPython 3.11–3.14です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install -U "hermes-scope-recall[codex]"` で導入します。
2. `scope-recall setup` を実行し、検出されたホストとストア構成を確認してセットアップを確定します。
3. ホスト側で連携を承認し、新しいセッションで記憶の保存と再検索を確認します。

## 変更履歴

- 2027-01-02: 初回登録
