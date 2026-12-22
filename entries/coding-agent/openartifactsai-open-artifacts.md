---
name: "Open Artifacts"
genre: "coding-agent"
url: "https://github.com/openartifactsai/open-artifacts"
repo: "openartifactsai/open-artifacts"
license: "Apache-2.0"
stars: 1950
language: "TypeScript"
created: "2026-11-17"
updated: "2026-12-22"
forks: 170
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 90673
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135051046410133743"]
fetched_at: "2026-12-22T03:59:20.774131+00:00"
---

# Open Artifacts

## 出来ること

- 公式READMEの説明では、Claude Code、Codex、Cursorなどのコーディングエージェントが成果物のファイルを作成し、ローカルページ上で編集・コメント・書き出しできる。コメントをエージェントのセッションへ戻す機能も説明されている。対象はスライド、デザイン、デザインシステム、ホワイトボード、表計算、データダッシュボード、文書、アニメーション、自由形式のHTMLページ。これらはREADME記載の機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEによると、旧 baoyu-design を発展させ、ローカルデーモン、共通ページ枠、`/open-artifacts` スキル、エージェントアプリ向けプラグインを備えたエージェント非依存の形式として再構築したプロジェクト。

## 依存関係

- READMEのクイックスタートでは Node.js 22.18 以上を案内し、GitHubからインストールするアプリではGitも必要としている。プラグインの多くはランタイムとエディターを含むと記載。

## 実行条件

- READMEではローカルマシン上で動作し、アカウントや特定モデル・ベンダーを必要とせず、成果物をクラウドへアップロードしないと説明している。モデルを使うページやエディターでは、利用者が選択して許可したAPIキーまたはローカルのエージェントアプリを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのプラグイン導入手順は、Node.js 22.18 以上（GitHub経由で導入するアプリではGitも）を用意し、利用するエージェントアプリのコマンドでインストールする方法。CLIから管理する場合の記載例は `npm install -g @openartifactsai/cli`、続けて `open-artifacts agents list` と `open-artifacts agents install claude-code`。

## 変更履歴

- 2026-12-22: 初回登録
