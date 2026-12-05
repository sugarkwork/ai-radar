---
name: "CPA Manager Plus"
genre: "model-serving"
url: "https://github.com/seakee/CPA-Manager-Plus"
repo: "seakee/CPA-Manager-Plus"
license: "MIT"
stars: 4100
language: "Go"
created: "2026-05-17"
updated: "2026-11-21"
forks: 463
open_issues: 60
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 77018
archived: false
flags: ["unverified"]
risk_notes: "対応する自然言語はREADMEでは確認できず、日本語対応は不明。READMEはデモデータを架空のものと説明しており、実環境での効果は確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119519324146905479"]
fetched_at: "2026-11-22T14:24:41.743445+00:00"
---

# CPA Manager Plus

> 出典の確認日時: 2026-11-22 14:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- CPA / CLIProxyAPIのプロバイダー設定、認証情報、OAuth、APIキー、モデル別名、プラグインなどを管理する。リクエスト履歴をローカルSQLiteに保存して検索し、ステータス、遅延、トークン、キャッシュ、秘匿化された失敗情報を調べられる。モデルやプロバイダー、アカウントなどによる利用量・推定コストの分析、CodexとxAIアカウントの状態・クォータ確認や制御付き自動処理もREADMEに記載されている。

## 目的・背景

- リクエスト失敗の状況、費用の内訳、アカウントやクォータの状態を把握するための、セルフホスト型管理パネルおよび可観測性ダッシュボードとして説明されている。

## 依存関係

- リクエスト履歴の保存にはローカルSQLiteを使用する。モデル価格はmodels.devから同期し、LiteLLMとOpenRouterを代替情報源として使用できるとREADMEにある。

## 実行条件

- Full ModeはDockerコンテナまたはネイティブパッケージで動作するとREADMEに記載されている。Linux、macOS、Windowsのamd64/arm64に対応するとされる。読み取り専用ルートファイルシステムや非rootユーザーで動かす場合は、SQLite用の書き込み可能な一時ディレクトリとデータベースファイルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartおよびInstall案内から導入手順を確認する。用途に応じてCPA上の軽量パネルか、履歴・分析・自動処理を含むFull Modeを選ぶ。デモは架空データのみで、実環境の管理や監視には接続できないとREADMEに明記されている。

## 変更履歴

- 2026-12-05: 初回登録
