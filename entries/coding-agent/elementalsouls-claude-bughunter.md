---
name: "Claude-BugHunter"
genre: "coding-agent"
url: "https://github.com/elementalsouls/Claude-BugHunter"
repo: "elementalsouls/Claude-BugHunter"
license: "MIT"
stars: 39586
language: "Python"
created: "2026-05-05"
updated: "2026-12-19"
forks: 3649
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8200
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は83 skills・15 slash commandsとするが、対象リポジトリの公式READMEは87 skills・17 slash commandsと記載している。 元投稿の「83 skills・15 slash commands」は公式READMEの記載と異なるため、READMEにある87 skills・17 slash commandsを採用。READMEの機能説明やデモは独立した性能・動作測定ではない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Ryrenz/status/2121991640726306969"]
fetched_at: "2026-12-19T12:28:26.177850+00:00"
---

# Claude-BugHunter

## 出来ること

- 公式READMEは、公開済み脆弱性報告を参考にしたAgent Skills群を提供し、WebアプリやAPIの脆弱性調査、外部攻撃面の調査、クラウド設定不備の調査、報告作成などを支援すると説明している。681件の公開報告パターンを収録し、READMEによれば633件は個別に引用・監査可能。Claude CodeのほかOpenCode、OpenAI Codex CLI、Hermes Agent、Google AntiGravityにも知識レイヤーを配置できる。スラッシュコマンドとhuntエンジンはClaude Code専用とREADMEに記載。効果やデモの実用性は独立検証していない。

## 目的・背景

- 作者は公開された脆弱性報告のパターンや調査手法をAgent Skillsにまとめ、バグバウンティや外部レッドチーム調査を支援する用途を掲げる。READMEでは内部Active Directory攻撃やC2フレームワークなどを対象外としている。利用時は対象の許可とスコープを確認すること。

## 依存関係

- README記載のプラグイン方式にはClaude Codeのプラグイン機能が必要。コピー方式はGitとOS別インストーラーを使う。HackerOne APIのユーザー名とトークンは任意で、READMEによれば未設定でもスキル、コマンド、公開MCP機能を利用できる。

## 実行条件

- READMEはmacOS/Linux向けにbash scripts/install.sh、Windows向けにpwsh ./scripts/install.ps1を案内している。複数ハーネスへの配置には--all（PowerShellでは-All）を案内。実行環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code内で /plugin marketplace add elementalsouls/Claude-BugHunter を実行し、続けて /plugin install claude-bughunter@elementalsouls を実行する。公式README掲載の手順。

## 変更履歴

- 2026-12-19: 初回登録
