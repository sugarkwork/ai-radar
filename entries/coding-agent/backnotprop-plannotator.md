---
name: "Plannotator"
genre: "coding-agent"
url: "https://github.com/backnotprop/plannotator"
repo: "backnotprop/plannotator"
license: "Apache-2.0"
stars: 17214
language: "TypeScript"
created: "2025-12-28"
updated: "2026-12-12"
forks: 1405
open_issues: 183
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 498846
archived: false
flags: ["unverified"]
risk_notes: "投稿の「11月10日から13日に四つのバージョンを公開」という更新頻度の主張は、添付READMEでは確認できない。READMEには対応エージェントの列挙やコマンド例があるが、実用性・再現性は独立確認されていない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/Ryrenz/status/2121312163948077514"]
fetched_at: "2026-12-12T04:18:50.565669+00:00"
---

# Plannotator

## 出来ること

- 公式READMEによると、PlannotatorはAI coding agent向けのローカル・ブラウザー型レビュー画面。計画、仕様書、Markdown、メッセージ、HTMLなどに注釈を付け、フィードバックをagentへ送れる。ローカル変更やGitHub/GitLabのPRのdiffレビューにも対応し、Git、GitButler、Jujutsu（jj）、Perforce（p4）も列挙されている。READMEはClaude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness、ZCode、Piを対応agentとして記載。Inboxではagentから届いた質問やファイルに応答でき、返信は質問元のセッションに戻ると説明されている。

## 目的・背景

- AI agentが提示した計画やコードをブラウザー上でレビューし、注釈やコメントをagentに返すためのツール。ローカルに動作するレビュー画面として公式READMEが説明している。

## 依存関係

- READMEの例では、ファイル・フォルダー注釈、URL取得、HTMLのレンダリング、GitHub/GitLabレビューなどのコマンドが示されている。Inboxの連携はClaude Code、Pi、OpenCodeではPlannotatorのプラグイン経由、その他のagentではMCP経由と説明される。機能ごとの追加依存関係は添付READMEからは確認できない。

## 実行条件

- README記載のコマンド例：`/plannotator-annotate README.md`（Markdownファイル）、`/plannotator-annotate src/`（フォルダー）、`/plannotator-annotate https://docs.rs/…`（URL）、`/plannotator-annotate report.html --render-html`（HTMLのレンダリング）、`/plannotator-review`（未コミット変更）、`/plannotator-review <github-pr-url>`（GitHub PR）。Codexではスラッシュコマンドの代わりに`!plannotator …`または`$plannotator-*` skillsを使うとの記載がある。これらはREADME記載の手順であり、実用性・再現性は独立確認されていない。

対応言語: READMEで利用者向け自然言語として明示されているのは英語、簡体字中国語、ベトナム語のREADME翻訳。製品機能における入力・出力の対応自然言語は記載から確認できない。（出典: https://github.com/backnotprop/plannotator）
日本語対応: 不明。添付READMEは日本語の対応・非対応を明記していない。（出典: https://github.com/backnotprop/plannotator）

## 最短手順

- 公式READMEの例に従い、agentのコマンド欄で`/plannotator-annotate README.md`を実行してMarkdownを注釈する。Inboxを使う場合は`plannotator inbox`を実行する。READMEはコマンド実行後にブラウザーでレビュー画面が開くと説明している。

## 変更履歴

- 2026-12-12: 初回登録
