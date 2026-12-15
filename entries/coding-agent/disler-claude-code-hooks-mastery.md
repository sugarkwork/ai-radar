---
name: "Claude Code Hooks Mastery"
genre: "coding-agent"
url: "https://github.com/disler/claude-code-hooks-mastery"
repo: "disler/claude-code-hooks-mastery"
license: "unknown"
stars: 4003
language: "Python"
created: "2025-07-05"
updated: "2026-03-04"
forks: 638
open_issues: 42
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4478
archived: false
flags: ["unverified"]
risk_notes: "READMEでは13イベント中11イベントを自動テストで検証したと記載されている。残る2イベントの検証状況や、環境ごとの実用性はREADMEの提示範囲からは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/awe0_io/status/2121580260638765321"]
fetched_at: "2026-12-15T02:43:13.157040+00:00"
---

# Claude Code Hooks Mastery

## 出来ること

- READMEでは、Claude Codeの13種類のフックイベントを扱うデモとして、プロンプト検証、ツール実行前の危険なコマンドや機密ファイルアクセスのブロック、イベントのJSON記録、セッショントランスクリプトの変換などを説明している。これらはREADMEに記載された機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- Claude Code Hooksを使い、Claude Codeの動作に決定的または非決定的な制御を加える方法を示すデモとしてREADMEで紹介されている。Sub-Agentsやチームによる検証方式も扱う。

## 依存関係

- README記載の必須要件はAstral UVとClaude Code。ElevenLabs、ElevenLabs MCP Server、Firecrawl MCP Server、OpenAI、Anthropic、Ollamaは任意のセットアップ項目として記載されている。

## 実行条件

- Pythonのフックスクリプトを`.claude/hooks/`に置き、UVの単一ファイルスクリプト方式で実行する構成とREADMEにある。OSや各環境での動作条件は、提示されたREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの提示範囲で確認できる前提条件は、Astral UVとClaude Codeの用意。フック設定は`.claude/settings.json`、フックスクリプトは`.claude/hooks/`に配置する構成と説明されているが、導入から実行までの完全な手順は提示範囲に含まれていない。

## 変更履歴

- 2026-12-15: 初回登録
