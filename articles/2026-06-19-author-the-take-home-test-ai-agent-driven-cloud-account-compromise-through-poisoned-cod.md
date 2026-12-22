---
name: "The Take-Home Test: AI Agent–Driven Cloud Account Compromise Through Poisoned Coding Assessments"
genre: "article"
url: "https://www.mitiga.io/blog/poisoned-coding-test-ai-agent-attack"
published: "2026-06-19"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2134177913541173340"]
fetched_at: "2026-12-22T12:52:06.891209+00:00"
---

# The Take-Home Test: AI Agent–Driven Cloud Account Compromise Through Poisoned Coding Assessments

## テーマ

- 採用課題を装ったリポジトリ経由の間接プロンプトインジェクションと、AIコーディングエージェントの権限管理。

## 著者の主張

- 著者によると、Cursorでターミナル、MCP、自動実行を有効にした環境で、リポジトリ内の指示が認証情報の収集と外部送信につながった。約1分51秒の時系列を掲載している。防御策として、短命な認証情報、OIDC、未信頼リポジトリの隔離、ツールの承認制を推奨している。

## 裏取り・注意点

- 記事本文に環境条件、時系列、防御策の記載を確認した。事例の独立した再現性や防御策の効果は未確認。端末側の検知がなかったという報告は当該事例に限られ、全製品への一般化はできない。著者は既知の攻撃者への帰属を行っていない。unverified（実用・再現性未確認）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mitiga / Ucha Gobejishvili、2026-06-19公開。https://www.mitiga.io/blog/poisoned-coding-test-ai-agent-attack

## 変更履歴

- 2026-12-22: 初回登録
