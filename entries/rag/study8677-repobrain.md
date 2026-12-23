---
name: "RepoBrain"
genre: "rag"
url: "https://github.com/study8677/repobrain"
repo: "study8677/repobrain"
stars: 1382
forks: 365
open_issues: 94
size_kb: 8109
language: "Python"
created: "2025-11-19"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2133975610620035144"]
fetched_at: "2026-12-23T09:30:26.440487+00:00"
---

# RepoBrain

## 出来ること

- READMEによると、コードをモジュール単位で分析し、.repobrain/ に知識を保存する。rb-ask は関連する知識へ質問を振り分け、ファイルパスと行番号を伴う回答を返す。Claude Code と Codex CLI はネイティブプラグインに対応する。

## 目的・背景

- 既存リポジトリの構造や実装経路を調べ、複数の開発環境で同じ知識を共有するためのツール。作者は更新失敗時も既存の知識を保持すると説明している。回答精度や実用性は独立に検証していない。

## 依存関係

- Python 3.10以上、Git、設定済みモデルバックエンド。ログイン済みのヘッドレスCLIまたはOpenAI互換APIを利用できるとREADMEに記載されている。

## 実行条件

- Gitに最低1コミットが必要。更新前に作業ツリーをクリーンにする。初回の知識生成には設定済みモデルを使用し、大規模リポジトリでは数分以上かかる場合がある。対応OSの詳細は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象プロジェクトでAIアシスタントに AI_INSTALL.md を読み、導入するよう依頼する。
2. インストールとモデル設定後、プロジェクト直下で `rb-refresh` を実行する。
3. `rb-ask "How does authentication work in this project?"` で質問する。
4. 全知識を再生成する場合は `rb-refresh --full` を使用する。質問時には自動更新されない。

## 変更履歴

- 2026-12-23: 初回登録
