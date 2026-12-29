---
name: "Claude Code Skills"
genre: "coding-agent"
url: "https://github.com/kkoppenhaver/cc-skills"
repo: "kkoppenhaver/cc-skills"
license: "unknown"
stars: 9
language: "Python"
created: "2026-01-17"
updated: "2026-07-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 135
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンス情報を各スキルのディレクトリで確認するよう案内している。リポジトリ全体および個別スキルの利用条件はここでは確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:47:51.188436+00:00"
---

# Claude Code Skills

## 出来ること

- READMEには、コピーライティングや既存文の編集、コンテンツ戦略、事実確認、SNS投稿の作成・予約、マーケティング案、HyperFramesを使ったHTML動画制作、画像生成、Web UI制作などのスキルが掲載されている。個別スキルの説明に基づく機能一覧で、独立した動作確認は行っていない。

## 目的・背景

- Claude Codeに専門的なワークフローを追加するカスタムスキル集。READMEでは、Claudeが関連する依頼を検出して自動的に呼び出す方法と、`/tweet`、`/nano-banana`などのスラッシュコマンドで明示的に呼び出す方法を説明している。

## 依存関係

- READMEが明記する追加要件は、tweetでbird CLI、featured-imageとfact-checkでheadless ChromiumまたはWebアクセス、hyperframesでHyperFrames CLI。nano-bananaやtweet、linkedin、kit-broadcastの一部機能には、それぞれGEMINI_API_KEY、TYPEFULLY_API_KEY等の認証情報が必要と記載されている。

## 実行条件

- READMEでは、各スキルはディレクトリ内のSKILL.mdで定義され、Claude Codeで利用できるとしている。認証情報が必要なスキルについては`~/.claude/settings.json`への設定例を掲載している。個々のスキルの環境要件や利用条件はスキルごとに異なる可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで関連する依頼を入力して自動呼び出しを使うか、README記載のスラッシュコマンド（例：`/tweet`、`/nano-banana`）で呼び出す。APIキーが必要な機能を使う場合はREADMEの設定例に従って設定する。

## 変更履歴

- 2026-12-29: 初回登録
