---
name: "Meridian"
genre: "coding-agent"
url: "https://github.com/rynfar/meridian"
repo: "rynfar/meridian"
license: "MIT"
stars: 2240
language: "TypeScript"
created: "2026-01-20"
updated: "2026-12-09"
forks: 261
open_issues: 82
commits_30d: 73
commit_cadence: "daily"
commits_90d: 100
size_kb: 57137
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとAntigravity対応はv1.74.0以降のpreviewで、OSやagyの版によって検証状況が異なります。Linux/Windowsの認証付き検証は未完了で、一部機能も未完成です。機能説明はREADMEの記述であり、この審査で独立した実機検証はしていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134906930493624721"]
fetched_at: "2026-12-21T16:50:27.460429+00:00"
---

# Meridian

## 出来ること

- 公式READMEによると、Pi、OpenCodeなどの対応クライアントをローカルAPI経由でClaudeおよびAntigravityに接続し、ブラウザーまたは任意のMacアプリからプロバイダー、リクエスト、使用量を管理できます。Claude側はAnthropic Agent SDK、Antigravity側は公式のサインイン済みagy CLIを利用します。クライアントAPIはAnthropic Messages、OpenAI Chat Completions、文書化されたResponsesの一部に対応すると説明されています。Antigravityはpreviewで、アカウント権限、モデルの利用可能性、サブスクリプション制限が適用されます。

## 目的・背景

- READMEは、PiやOpenCodeなどのコーディングクライアントからClaudeとAntigravityをサブスクリプション経由で使い、ブラウザーや任意のMacアプリでプロバイダーと利用状況を管理する用途を掲げています。リクエストはプロバイダー境界で変換され、Claudeのアカウント振り分けやキャッシュ動作と、AntigravityのCLIセッションや権限を分けて扱うとの説明です。

## 依存関係

- ClaudeバックエンドのクイックスタートにはNode.js 22以降が必要です。Antigravity previewは公式Antigravity CLI（agy）を使い、README記載の互換性ゲートはagy 1.5.27です。Macアプリは任意で、npmパッケージはElectronをインストールしません。

## 実行条件

- Claudeの最短起動はグローバルnpmインストール、claude login、meridianの順です。Piなどのクライアント設定は個別ガイドを参照します。AntigravityはREADME記載の対応条件でagyにサインインし、有料超過クレジットを無効にしてから、Meridian 1.74.0以降を指定環境変数とともに起動します。Macデスクトップ版はApple Silicon向けpreviewとして説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude: Node.js 22以降を用意し、`npm install -g @rynfar/meridian`、`claude login`、`meridian`を実行します。Antigravity preview: 公式agy CLIをインストールして`agy`でサインインし、有料超過クレジットを無効にします。続いて`npm install -g @rynfar/meridian@1.74.0`を実行し、`MERIDIAN_BACKEND=antigravity`、`MERIDIAN_AGY_ALLOW_TOOL_BRIDGE=1`、`MERIDIAN_AGY_STATE_PATH="$HOME/.local/state/meridian/antigravity.sqlite"`、`MERIDIAN_PORT=3457`を設定して`meridian`を起動します。READMEはクライアント側でConnect Pi / OpenCodeを使う手順も案内しています。ツールブリッジを有効にするとクライアント権限でツールが実行され、SQLiteパスはサービス再起動をまたいだ状態保存に使われますが、未完了アクションの復旧を保証しないと説明されています。

## 変更履歴

- 2026-12-22: 初回登録
