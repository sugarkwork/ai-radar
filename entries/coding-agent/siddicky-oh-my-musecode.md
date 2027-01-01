---
name: "oh-my-musecode"
genre: "coding-agent"
url: "https://github.com/siddicky/oh-my-musecode"
repo: "siddicky/oh-my-musecode"
license: "unknown"
language: "JavaScript"
created: "2026-09-09"
updated: "2026-12-23"
forks: 0
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 376
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できず、リポジトリAPIでもライセンスはunknownです。README記載の機能や実行例は作者による説明で、独立した動作確認ではありません。 GitHub APIでライセンスを確認できていません。"
stars: 0
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:14:08.135581+00:00"
---

# oh-my-musecode

## 出来ること

- READMEによると、Muse CLI向けに `/deep-interview`、`/deep-dive`、`/trace`、`/ralplan`、`/ralph`、`/team`、`/cancel` のスキルを提供します。QuickJSのWASMサンドボックスを使うワークフローランタイムも含み、PTCツール呼び出しとサブエージェントの並列実行を扱います。ランタイムはライブラリとして提供され、MCPツールやCLIコマンドにはまだ接続されていないとREADMEに記載されています。

## 目的・背景

- 曖昧な依頼から仕様化、計画、実装、受け入れ条件の確認までを段階的に進める、Muse向けの開発ハーネスとして説明されています。各スキルは明示的に呼び出す方式で、自動連鎖はしません。

## 依存関係

- README記載のnpm導入にはNode.js 20以上と `muse` コマンドが必要です。

## 実行条件

- READMEでは、Muse 1.3.0-R3057.1でプラグイン経由の導入、プラグイン非対応ビルドではスキルと設定の別経路を案内しています。導入後はMuseを再起動し、`npx -y @siddicky/oh-my-musecode doctor` を実行して `doctor: healthy` を確認する手順です。ワークフロー機能の利用可否はMuse側のロールアウト設定にも依存するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、Node.js 20以上とMuse CLIを用意して `npx -y @siddicky/oh-my-musecode install` を実行します。Museを再起動し、`npx -y @siddicky/oh-my-musecode doctor` で導入状態を確認します。

## 変更履歴

- 2027-01-01: 初回登録
