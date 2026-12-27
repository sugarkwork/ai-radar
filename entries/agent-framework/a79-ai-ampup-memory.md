---
name: "AmpUp Memory"
genre: "agent-framework"
url: "https://github.com/A79-ai/ampup-memory"
repo: "A79-ai/ampup-memory"
license: "Apache-2.0"
stars: 75
language: "Rust"
created: "2026-11-10"
updated: "2026-12-27"
forks: 12
open_issues: 30
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 79479
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク結果や性能上の効果はプロジェクト作者の報告であり、独立検証は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131593887168766198"]
fetched_at: "2026-12-27T12:45:55.103779+00:00"
---

# AmpUp Memory

## 出来ること

- AIエージェントやアプリで、ユーザーごとの情報をセッションをまたいで保存・検索する。過去の実行結果から助言を学ぶ機能、出典付きの事実検索、Studio UIをREADMEで紹介している。READMEにある性能値は作者によるベンチマーク報告。

## 目的・背景

- 繰り返す作業でエージェントが過去の実行から助言を得られるようにし、出典を示す検索情報やユーザー別の記憶を利用できるようにする。

## 依存関係

- READMEの例ではPythonパッケージを `pip install "ampup-memory[local]"` で導入する。詳細な依存パッケージ一覧は確認できていない。

## 実行条件

- READMEではPython、TypeScript、HTTP API、MCPから利用できると記載。ローカル利用はサーバー起動・アカウント・APIキー不要と説明されている。クラウド構成は `AMPUP_MEMORY_PLATFORM` の設定とサーバー起動が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル利用は `pip install "ampup-memory[local]"` を実行し、Pythonで `from ampup_memory import Memory`、`memory = Memory()` として開始する。`memory.for_user("alice@example.com")` でユーザー領域を取得し、`add(...)` で保存、`search(...)` で検索する。

## 変更履歴

- 2026-12-27: 初回登録
