---
name: "PAL MCP"
genre: "mcp-server"
url: "https://github.com/BeehiveInnovations/pal-mcp-server"
flags: ["unverified"]
risk_notes: "添付READMEではライセンス、料金、各プロバイダーの利用条件を確認できない。APIキー取得の説明は途中で途切れているため、完全なセットアップ手順は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "BeehiveInnovations/pal-mcp-server"
stars: 11936
forks: 1040
open_issues: 155
size_kb: 4414
language: "Python"
created: "2025-06-08"
updated: "2026-11-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2133564811107528738"]
fetched_at: "2026-12-25T06:24:24.719844+00:00"
---

# PAL MCP

## 出来ること

- READMEによると、MCP経由で複数のAIモデルにコード分析やレビューを依頼し、会話の文脈を引き継げる。clinkは外部CLIを呼び出し、別のコンテキストでレビューなどを行うためのツールとして説明されている。

## 目的・背景

- Claude CodeやCodex CLIなどから他のモデルの意見を取得し、レビュー、計画、実装後の確認をつなぐ用途。READMEにはGemini Proとo3を使うコードレビュー例がある。

## 依存関係

- READMEの前提条件はPython 3.10以上、Git、uv。APIキーは一つ以上のプロバイダーから取得する手順が示されている。

## 実行条件

- READMEはClaude Code、Codex CLI、Gemini CLI、Qwen Code CLI、Cursorなどとの連携を紹介している。clinkで外部CLIを利用する場合の個別の導入・認証条件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上、Git、uvを準備し、READMEのQuick Startに従って利用するプロバイダーのAPIキーを取得する。添付範囲にはその後のインストール・設定コマンドがないため、手順全体は確認できない。

## 変更履歴

- 2026-12-25: 初回登録
