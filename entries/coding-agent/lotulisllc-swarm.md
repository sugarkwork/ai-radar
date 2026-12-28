---
name: "Swarm"
genre: "coding-agent"
url: "https://github.com/lotulisllc/Swarm"
repo: "lotulisllc/Swarm"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 12244
archived: false
flags: ["unverified"]
risk_notes: "READMEは、複数コンピューター・セッション数に設定上の上限はない一方、数台での使用実績しかなく数十台では試していないと説明している。タスク同時実行数は各コンピューター3件が初期値。投稿文はライセンスを非商用利用無料と説明しているが、添付READMEにライセンス条件の本文がなく、利用条件は確認できない。READMEではWindowsは未試行とされている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137526494671015950"]
fetched_at: "2026-12-28T15:14:11.861062+00:00"
---

# Swarm

## 出来ること

- Claude Code、Codex、Mistral Vibeのセッションファイルを読み取り、複数コンピューターで動くコーディングエージェントの状態と、未コミット・未プッシュ・未マージのGit作業を1つのダッシュボードに表示する。許可した場合はタスクの開始・返信・停止も可能。タスクキュー、別エージェントによるレビュー、作業引き継ぎ、プロジェクトごとの共有ノート、スマートフォン通知などをREADMEで案内している。

## 目的・背景

- 各コンピューターのエージェントセッションや残っているGit作業をまとめて把握するためのダッシュボード。セッションファイルを数秒ごとに読み取り、実行中のプロセスも確認して長時間テストと停止状態を見分けるとREADMEは説明している。複数コンピューターでの利用は数台までの経験で、数十台では試していないとの記載がある。

## 依存関係

- Node.js 20以降とGitが必要。複数コンピューターを接続する場合、各コンピューターにSwarmのフォルダー、Node.js、Gitを用意し、ダッシュボード側からSSH鍵ログインできるよう設定する。READMEはフレームワークやパッケージを使わないJavaScriptと説明している。

## 実行条件

- READMEが要件として挙げるOSはmacOSまたはLinux。Windowsは未試行。少なくとも1つのAIコマンド（Claude Code、Codex、Gemini CLI、Grok Build、Muse Code、Mistral Vibeなど）をそのコンピューターで事前に使用している必要がある。サンプルデータでのプレビューは `SWARM_CONFIG=examples/demo.json npm start`。READMEはタスク実行を各コンピューター3件までに制限し、`maxTasks`で変更できると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は `git clone <address> swarm`、`cd swarm`、`npm link`、`swarm`。サンプルデータで試す場合は `SWARM_CONFIG=examples/demo.json npm start` を実行し、ブラウザーで表示する。複数コンピューターをつなぐには各機器でリモートログインとSSH鍵認証を設定し、Swarm、Node.js、Gitを用意した後、ダッシュボードから接続する。

## 変更履歴

- 2026-12-28: 初回登録
