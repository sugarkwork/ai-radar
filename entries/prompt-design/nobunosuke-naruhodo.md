---
name: "naruhodo"
genre: "prompt-design"
url: "https://github.com/nobunosuke/naruhodo"
repo: "nobunosuke/naruhodo"
license: "MIT"
stars: 30
language: "unknown"
created: "2026-12-11"
updated: "2026-12-13"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3937
archived: false
flags: ["unverified"]
risk_notes: "READMEの比較値は作者による報告で、独立実測ではありません。naruhodo側は4回の生成から1件を選び、スキルなし側は1回目を使用したと記載されています。生成結果の実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135934339477131383"]
fetched_at: "2026-12-24T03:53:45.461761+00:00"
---

# naruhodo

## 出来ること

- 説明ページの図を内容に合わせて作り、文章量を抑えて補足をツールチップやトグルに入れるようAIに指示する。READMEは、実際の画面や公式サイトのロゴ、一次ソースの数値を素材として使い、絵文字を避けて線画アイコンを使い、提出前に画面を確認して崩れや読みにくさを直す方針を説明しています。Claudeのアーティファクトが使える環境ではアーティファクト、使えない環境ではHTML 1ファイルを作るとしています。

## 目的・背景

- 文章の多い説明ページになりがちな課題に対し、開いた時に内容を把握しやすい、図解中心のページを作らせることを目的としています。

## 依存関係

- READMEはClaude Codeのプラグイン、`npx skills add`、Claude.aiへのZIPアップロードでの導入を案内しています。また、スキルを読めるエージェントで利用できるとしています。個別の依存パッケージや追加の実行環境要件はREADMEに記載されていません。

## 実行条件

- スキル名を明示して呼び出した場合に動作します。通常は`/naruhodo`、プラグイン導入時は`/naruhodo:naruhodo`で呼び出します。Claude.aiでは設定画面からnaruhodo.zipをアップロードする方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add nobunosuke/naruhodo`で導入する。2. タスクの前に`/naruhodo`を付けて、作成したい説明ページを依頼する。Claude Codeのプラグインとして導入した場合は`/naruhodo:naruhodo`を使います。

## 変更履歴

- 2026-12-24: 初回登録
