---
name: "Mnemon"
genre: "agent-framework"
url: "https://github.com/mnemon-dev/mnemon"
flags: ["unverified"]
risk_notes: "元投稿の自動重複排除と意図に応じた検索の詳細は添付READMEでは確認できない。"
repo: "mnemon-dev/mnemon"
stars: 804
forks: 89
open_issues: 17
size_kb: 18088
language: "Go"
created: "2026-02-20"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 29
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133459677929455939"]
fetched_at: "2026-12-25T06:01:29.885639+00:00"
---

# Mnemon

## 出来ること

- AIエージェントの判断や知識をセッション間で保存・関連付け・検索する。Memoryの主要操作は remember、link、recall。ローカルWeb画面で知識グラフを閲覧できる。別途提供されるIndexは全文検索と読み取り専用SQL、Horizonは版管理された記録の整理を担う。

## 目的・背景

- ホスト側のLLMが記憶する内容や関連付けを判断し、バイナリが保存、索引、検索、減衰などの決定的な処理を担当する設計。READMEでは時間・実体・意味・因果の4種類の辺を持つ知識グラフを紹介している。

## 依存関係

- npm経由のMemory導入にはNode.js 22以上が必要。npmはOS・CPUに対応するネイティブバイナリを導入する。Go 1.24以上がREADMEのバッジに記載されている。

## 実行条件

- Memory CLIはWindows、macOS、Linuxをサポート。Claude Code、Codex、Cursor等へのセットアップ手順がある。READMEによればホストLLMを利用する設計で、Claude Max / Proでは別のAPIキーは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install --global @mnemon-dev/mnemon を実行し、mnemon --version で確認する。Codexでは mnemon setup --target codex --yes を実行する。Web閲覧には mnemon web を使用する。

## 変更履歴

- 2026-12-25: 初回登録
