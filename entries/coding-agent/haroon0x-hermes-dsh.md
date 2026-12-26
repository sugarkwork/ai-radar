---
name: "hermes-dsh"
genre: "coding-agent"
url: "https://github.com/haroon0x/hermes-dsh"
repo: "haroon0x/hermes-dsh"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-18"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 82
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124352205700346355"]
fetched_at: "2026-12-26T20:28:06.735783+00:00"
---

# hermes-dsh

## 出来ること

- READMEでは、HermesからDeepSeek Harnessのエージェントを動かすプラグインとして説明されています。`dsh_agent`は一回実行、`dsh_session`はACPを既定の転送方式とする対話セッションに対応し、セッションの再開、進捗取得、キャンセル、モデル設定、複数エージェントへのタスク分配を行えます。並列実行は最大8エージェントまでと記載されています。

## 目的・背景

- READMEは、HermesからDeepSeekをモデルプロバイダーとして利用することと、DeepSeek Harness自体のエージェントループを動かすことを区別しています。このプラグインは後者を起動し、Harness側のツール、サンドボックス、承認プロンプト、セッション状態を使うと説明しています。

## 依存関係

- READMEの記載では、Hermes 0.22以上、DeepSeek Harness 0.2.x、Python 3.10以上が必要です。実行には`dsh`コマンドを使い、通常の一回実行では`--profile headless --json`、セッションでは既定で`--profile acp`を利用します。SDK転送方式も選べますが、READMEではキャンセル機能がないと説明されています。

## 実行条件

- READMEの導入例は`hermes plugins install haroon0x/hermes-dsh`の後に`hermes plugins enable dsh`を実行する方法です。複製したリポジトリから`~/.hermes/plugins/dsh`へ配置する方法も記載されています。READMEによれば、カタログ掲載はレビュー中で、GitHubからの`owner/repo`形式のインストールは利用できる一方、短縮名`dsh`でのインストールは掲載がマージされてから解決可能です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のコマンドでGitHubからプラグインをインストールし、`hermes plugins enable dsh`を実行します。
2. 一回実行する場合は`dsh_agent(task="...", cwd="/abs/project", timeout_s=900)`を呼び出します。
3. 対話セッションでは`dsh_session(action="start", cwd="/repo")`で開始し、返された`session_id`を使って`prompt`、`events`、`cancel`、`resume`などの操作を行います。
4. 独立した複数タスクは`dsh_session(action="fanout", cwd="/repo", max_parallel=4, tasks=[...])`で分配できます。

## 変更履歴

- 2026-12-26: 初回登録
