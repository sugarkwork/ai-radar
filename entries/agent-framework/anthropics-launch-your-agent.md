---
name: "launch-your-agent"
genre: "agent-framework"
url: "https://github.com/anthropics/launch-your-agent"
repo: "anthropics/launch-your-agent"
license: "Apache-2.0"
stars: 1788
language: "HTML"
created: "2026-06-16"
updated: "2026-09-23"
forks: 367
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 49
archived: false
flags: ["unverified"]
risk_notes: "READMEによると本リポジトリはメンテナンスされていません。利用にはClaude Codeへのサインインと、利用者自身のAnthropic APIキーが必要です。実行費用はREADMEで「cents」と説明されていますが、具体額や利用条件は確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2130482556462408116"]
fetched_at: "2026-12-28T23:20:52.961445+00:00"
---

# launch-your-agent

## 出来ること

- Claude Code上でClaude Managed Agents（CMA）のエージェントを組み立てる手順を案内するスキルです。要件の聞き取り、初期版の範囲決め、利用者自身のアカウントでの起動、評価と反復、必要に応じたスケジュール実行までを扱います。

## 目的・背景

- CMAのプリミティブを組み合わせて課題を解く方法を段階的に説明する教育用スキルです。READMEは、専用エージェントよりトークン消費が多いと説明しています。

## 依存関係

- Claude Codeが必要です。利用者自身のAnthropicアカウントのAPIキーを作成し、ローカルの`.env`ファイルに設定します。READMEはキーをチャットに入れないよう案内しています。

## 実行条件

- Claude Codeをインストールしてサインインした状態で、リポジトリ内から起動します。READMEにはAPIキーが必要で、実行費用は「cents」と記載されています。具体的な金額やアカウント条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/anthropics/launch-your-agent.git`で取得し、リポジトリへ移動して`claude`を起動します。Claude Code内で`/launch-your-agent`を入力します。スキルはこのフォルダー内でClaude Codeを実行すると自動で読み込まれ、別途インストールは不要とREADMEに記載されています。

## 変更履歴

- 2026-12-28: 初回登録
