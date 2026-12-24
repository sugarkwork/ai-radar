---
name: "devpool"
genre: "coding-agent"
url: "https://github.com/SuguruOoki/devpool"
repo: "SuguruOoki/devpool"
license: "unknown"
stars: 1
language: "Go"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 678
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、利用条件は不明です。投稿にあるPATH shim、Singleflightによる重複要求の統合、swapoutsを使った動的な実行制御は、添付READMEでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136120767335285170"]
fetched_at: "2026-12-24T20:14:52.119445+00:00"
---

# devpool

## 出来ること

- 複数のターミナルやGit worktreeから実行するビルドやテストを、1台のMac上の共通キューで管理するCLIです。`devpool run -- <command>`でコマンドを実行でき、`--async`ではジョブIDを受け取って、別のターミナルから状態確認、ログ追跡、取り消しができます。リポジトリを登録すると、`devpool test`などの短いコマンドも利用できます。

## 目的・背景

- READMEでは、ローカルデーモンがメモリの余裕、CPUの空き、同時実行数を確認し、開始できるジョブから実行すると説明しています。投稿にあるメモリ使用量の計測値や、重複要求の統合などの仕組みは添付READMEでは確認できません。

## 依存関係

- CLIとデーモンにはmacOS、Git、Go 1.27.5以降、Xcode Command Line Toolsが必要です。cgoとmacOSのSQLiteを使用します。基本的なキュー操作にはNode.jsやブラウザは不要とREADMEに記載されています。

## 実行条件

- README記載の実行環境はmacOSです。プロジェクト登録なしで任意のコマンドをキューに投入できます。Go、pnpm、Vite向けのプロジェクトテンプレートも記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`./scripts/install.sh`を実行して、`~/.devpool/bin`（既定）をPATHに追加した後、`devpool version`と`devpool doctor --read-only`を実行するものです。キューの基本操作は`devpool run --kind lightweight -- /bin/echo hello`などで試せます。

## 変更履歴

- 2026-12-24: 初回登録
