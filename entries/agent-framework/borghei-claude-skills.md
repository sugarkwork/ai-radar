---
name: "Claude-Skills"
genre: "agent-framework"
url: "https://github.com/borghei/Claude-Skills"
repo: "borghei/Claude-Skills"
license: "unknown"
stars: 1430
language: "HTML"
created: "2026-01-13"
updated: "2026-12-03"
forks: 262
open_issues: 4
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 44
size_kb: 46624
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジは「MIT + Commons Clause」と記載していますが、添付READMEだけではLICENSE本文や利用制限の詳細を確認できません。ライセンス条件は要確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/swapnil_1_618/status/2131314825640779867"]
fetched_at: "2026-12-27T19:32:05.719992+00:00"
---

# Claude-Skills

## 出来ること

- READMEでは、ビジネス、製品開発、エンジニアリング、コンプライアンスなど21分野の411スキルを提供すると説明しています。16エージェント、26スラッシュコマンド、Pythonツールも含むと記載されています。

## 目的・背景

- 業務別のスキルをAIアシスタントに追加し、質問への回答や成果物作成、付属ツールによるチェックを行うためのリポジトリです。READMEには、Claude系のほか複数のアシスタントで利用する手順が掲載されています。

## 依存関係

- README記載のCLI追加手順ではNode.js 18以上が必要です。付属Pythonツールは標準ライブラリのみを使うとREADMEに記載されています。

## 実行条件

- Claude Codeではプラグインマーケットプレイス経由で追加できます。Cursor、Codex、Gemini CLI、Copilot、Windsurf、Cline、Goose、Aider向けにはnpxコマンドによる追加手順が記載されています。ブラウザー版ではスキルをコピーして利用する方法も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、対応アシスタント向けに `npx @borghei/claude-skills add board-deck-builder` を実行してスキルを追加します。Claude Codeでは `/plugin marketplace add borghei/Claude-Skills` の後に必要なセットをインストールします。

## 変更履歴

- 2026-12-27: 初回登録
