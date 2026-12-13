---
name: "ccstatusline"
genre: "coding-agent"
url: "https://github.com/sirmalloc/ccstatusline"
repo: "sirmalloc/ccstatusline"
license: "MIT"
stars: 13784
language: "TypeScript"
created: "2025-08-08"
updated: "2026-12-07"
forks: 629
open_issues: 157
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 15268
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121469583353585687"]
fetched_at: "2026-12-13T19:23:54.266202+00:00"
---

# ccstatusline

## 出来ること

- Claude Code CLIのステータスラインをカスタマイズして、モデル情報、Gitブランチ、トークン使用量などをターミナルに表示する。設定TUIから複数のステータスライン、ウィジェットの追加・削除・並べ替え、色、カスタムテキスト、リアルタイムプレビューなどを設定できる。

## 目的・背景

- Claude Codeのステータスラインに表示する情報や外観を調整するためのツール。使用状況やキャッシュ関連情報、時間・速度などの表示ウィジェットもREADMEに記載されている。

## 依存関係

- Node.jsが必要。READMEにはNode.jsのバージョンバッジがあるが、必要な最小バージョンは提示された資料から確認できない。npmまたはBunのパッケージランナーを使う手順がある。

## 実行条件

- Claude Code CLIのステータスライン設定からコマンドとして実行する。READMEによると、設定TUIはLinux/macOSおよびWindows向けの案内があり、Windowsの手順は別資料に記載されている。ステータスラインのrefreshIntervalはClaude Code 2.1.97以降でサポートされる場合に初期値10秒となる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法で設定TUIを起動する: `npx -y ccstatusline@latest` または `bunx -y ccstatusline@latest`。TUIからウィジェットや表示を設定し、Claude Code settingsにインストールする。

## 変更履歴

- 2026-12-13: 初回登録
