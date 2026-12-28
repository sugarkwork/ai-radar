---
name: "Awesome Claude Code Mods"
genre: "coding-agent"
url: "https://github.com/karanb192/awesome-claude-code-mods"
repo: "karanb192/awesome-claude-code-mods"
license: "CC0-1.0"
stars: 1179
language: "JavaScript"
created: "2026-09-15"
updated: "2026-12-28"
forks: 274
open_issues: 61
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 324611
archived: false
flags: ["unverified"]
risk_notes: "独立したコミュニティカタログであり、Anthropic公式ディレクトリではない。スキャナーはソースを実行せずに検証するため、安全性や実行時互換性を保証しない。modの掲載や検証表示は個別modの安全性・動作を独立に確認した結果ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2137257238775341371"]
fetched_at: "2026-12-28T11:35:22.862267+00:00"
---

# Awesome Claude Code Mods

## 出来ること

- READMEでは、Claude Code向けmod 10,514件（2026-12-28の最終スキャン時点）のカタログを提供。各modの説明、アクセス情報、観測イベント、検証結果を一覧でき、名前・用途で検索してアクセス範囲で絞り込める。mod-finderプラグインから会話内で検索する方法や、modの作成・検証・共有に関する資料も案内している。

## 目的・背景

- modを導入する前に、Claude Codeがどの情報へアクセスできるかを確認できるようにする独立したコミュニティカタログ。GitHubの公開リポジトリを検索し、Claudeのvalidatorによる報告を記録している。Anthropic公式ディレクトリではない。

## 依存関係

- README記載のmod-finderの利用にはNode.js 18以降が必要。カタログの個々のmodにはそれぞれの要件があるため、各modの説明とアクセス情報を確認するよう案内されている。

## 実行条件

- READMEはClaude Code 2.1.287以降を利用条件として案内し、modsは既定で有効でfeature flagは不要としている。ローカルプラグインは `claude --plugin-dir ./path/to/plugin` で試せる。mod-finderの導入はClaude Codeのターミナルセッションで行い、インストール確認を完了してから `/reload-plugins` を実行する。Desktop Codeのローカルセッション向け設定はfinder/README.mdを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順では、Claude Codeのターミナルセッションで `/plugin install mod-finder --marketplace karanb192/awesome-claude-code-mods` を実行し、インストール確認を完了する。続けて `/reload-plugins` を実行し、例として「Find a mod that helps with code reviews」と尋ねる。インストール前に対象modのソースとアクセス情報を確認する。

## 変更履歴

- 2026-12-28: 初回登録
