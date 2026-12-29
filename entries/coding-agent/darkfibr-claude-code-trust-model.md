---
name: "Claude Code's trust model"
genre: "coding-agent"
url: "https://github.com/darkfibr/claude-code-trust-model"
flags: ["unverified"]
risk_notes: "READMEに引用されたベンダー回答と再現結果は独立に確認していない。報告対象はClaude Code 2.1.317のLinux x64環境であり、他のバージョンや環境での挙動は不明。"
repo: "darkfibr/claude-code-trust-model"
stars: 2
forks: 0
open_issues: 0
size_kb: 11
language: "Python"
created: "2026-11-03"
updated: "2026-11-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137840219999322319"]
fetched_at: "2026-12-29T15:14:17.846829+00:00"
---

# Claude Code's trust model

## 出来ること

- Claude Codeで信頼済みリポジトリの設定が後から変更された場合の挙動について、作者の再現報告とベンダー回答の引用を確認できる。作者は、プロンプト送信時のフックによるコマンド実行と、設定されたAPI接続先への認証情報・会話内容の送信を報告している。

## 目的・背景

- READMEによれば、作者はこの挙動を脆弱性とは主張せず、プロジェクト全体を信頼する設計について利用者が検討するために公開している。READMEはAnthropicセキュリティチームが想定どおりの動作として報告を終了したと述べている。実用性・再現性は未確認。

## 依存関係

- READMEはClaude Codeを対象としている。再現工程に必要なその他の依存関係は、添付READMEからは確認できない。

## 実行条件

- 作者の報告ではClaude Code 2.1.317、Linux x64、自身のマシンとアカウント、localhostの接続先でテストした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明と引用された回答を読み、信頼前および更新後にリポジトリの `.claude/` と `.claude/settings.json` を確認するという防御上の提案を参照する。詳細な防御策はリポジトリ内のDEFENSE.mdを参照。

## 変更履歴

- 2026-12-29: 初回登録
