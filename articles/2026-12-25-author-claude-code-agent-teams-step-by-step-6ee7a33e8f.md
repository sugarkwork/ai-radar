---
name: "Claude Code Agent Teams Step by Step"
genre: "coding-agent"
url: "https://www.youtube.com/watch?v=LNt5SVdhlno"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "動画内のTaskBoard構築やテスト実行結果は投稿者による実演の説明であり、独立した実機検証はしていない。環境や設定による再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136753397600776633"]
fetched_at: "2026-12-26T22:14:38.997947+00:00"
---

# Claude Code Agent Teams Step by Step

## テーマ

- Claude CodeのAgent Teamsを使って、API・Web UI・テスト・Dockerfileを含むタスク管理アプリを作る手順を紹介する動画。

## 著者の主張

- 動画説明欄によると、5体のAIエージェントでTaskBoardを作成し、TaskCompleted hookでnpm testを実行して、テストに通らないタスクの完了を止める構成を実演。Agent Teamsは実験的機能で、通常の1セッションより多くのトークンを使うとも説明している。

## 裏取り・注意点

- Claude Code公式ドキュメントでは、TaskCompleted hookはタスク完了時に実行され、終了コード2で完了を止めて標準エラーの内容をモデルへ返せると説明されている。動画の構成・実演結果は投稿者の説明であり、こちらでは独立検証していない。環境に応じた設定や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 動画と説明欄: https://www.youtube.com/watch?v=LNt5SVdhlno
Claude Code公式 Hooks reference: https://code.claude.com/docs/en/hooks

## 変更履歴

- 2026-12-26: 初回登録
