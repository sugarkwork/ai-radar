---
name: "Claude CodeとCodexをMCP Eventsで相互レビューする開発者の事例"
genre: "article"
url: "https://www.reddit.com/r/ClaudeAI/comments/1yuq5fi/claude_codes_new_mcp_events_support_is_changing/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "相互レビュー構成とMeshimizeの利用は投稿者本人の説明で、独立した動作確認は未確認。MCP EventsはAnthropic公式発表でもベータ機能とされている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137386500585292129"]
fetched_at: "2026-12-28T06:08:57.079769+00:00"
---

# Claude CodeとCodexをMCP Eventsで相互レビューする開発者の事例

## テーマ

- Claude CodeとCodexを別々のGit worktreeで並行稼働させ、MCP Eventsを使って相手側のセッションにコードレビューを依頼する開発者事例。

## 著者の主張

- 投稿者は、作業セッションが変更を終えると別会社のモデルを使う待機中のセッションにレビューを依頼する構成を説明している。ChatGPT Dotを調整役にし、最終的なマージとリリースの判断は自分で行うとしている。独立した視点を得られることを利点として挙げているが、これは投稿者の説明であり、効果の独立検証ではない。

## 裏取り・注意点

- Anthropic公式発表によると、Claude CodeはMCPサーバーのイベントを購読し、イベント到着時に動作できる機能をベータ提供している。公式発表では利用条件としてClaude Code v2.1.345以降、環境変数CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1、Pro・Max・Ultraプランが示されている。投稿者の具体的な相互レビュー構成やMeshimizeの動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿本文と投稿日、およびAnthropicのMCP Eventsベータ告知を参照。

## 変更履歴

- 2026-12-28: 初回登録
