---
name: "v2"
genre: "coding-agent"
url: "https://github.com/agentnativeinc/v2"
repo: "agentnativeinc/v2"
license: "MIT"
stars: 373
language: "Go"
created: "2026-11-23"
updated: "2026-11-25"
forks: 32
open_issues: 5
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 193
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/rileybrown/status/2126431351914233943"]
fetched_at: "2026-11-29T04:31:08.320867+00:00"
---

# v2

## 出来ること

- 動画プロジェクトのコードとテキストをGitで管理し、映像素材・音楽・レンダーを独自ストアに保存します。各バージョンを再現できるとREADMEは説明しています。`v2 diff`ではブラウザーで各版の再生・比較を行い、時間位置付きコメントをエージェントへの修正依頼として残せます。`v2 push`でv2.videoに共有します。これらはREADMEの説明であり、独立した動作検証はしていません。

## 目的・背景

- Claude CodeやCodexなどのコーディングエージェントを使った動画制作向けです。`v2 init`で、編集ごとに依頼プロンプトとともにバージョンを保存する使い方をエージェントに設定するとREADMEにあります。

## 依存関係

- READMEではgitとffmpegが必要とされています。ソースからビルドする場合はGoとNode 24も必要です。

## 実行条件

- READMEに記載されたインストール手順はmacOSおよびLinux向けです。プロジェクトの既存フォルダーまたは新規の空フォルダーで`v2 init`を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `curl -fsSL https://v2.video/install.sh | sh`でインストールし、動画プロジェクト内で`v2 init`を実行します。エージェントに編集を依頼した後、`v2 log`で版を確認し、`v2 diff`で比較・コメント、`v2 restore 3`で版を復元、`v2 push`で共有できます。

## 変更履歴

- 2026-12-04: 初回登録
