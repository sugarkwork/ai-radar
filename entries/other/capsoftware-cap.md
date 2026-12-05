---
name: "Cap"
genre: "other"
url: "https://github.com/CapSoftware/Cap"
repo: "CapSoftware/Cap"
license: "unknown"
stars: 25413
language: "Rust"
created: "2023-11-17"
updated: "2026-11-22"
forks: 2407
open_issues: 449
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 969880
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できるライセンス説明は、cap-camera* と scap-* の各crate群がMIT、その他はAGPLv3という範囲別の記述。API計測上のlicenseはunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/plusxbt/status/2123899005046599933"]
fetched_at: "2026-11-22T14:20:03.673062+00:00"
---

# Cap

> 出典の確認日時: 2026-11-22 14:19 UTC ～ 2026-11-22 14:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画面・カメラ・マイクを録画し、編集、共有、エクスポートできる。Instant Modeは録画中にアップロードして停止後に共有リンクを作成し、Studio Modeはローカル録画後に編集する。字幕・文字起こし、タイトル・要約・チャプター生成、コメントや視聴分析、チームワークスペースにも対応するとREADMEに記載。

## 目的・背景

- Loomのオープンソース代替として紹介され、録画データの保存先を選びたいチームや、会議をせずにデモ・報告・チュートリアルなどを共有する用途を挙げている。これらはREADMEでの説明。

## 依存関係

- ローカル開発ではNode.js 24以上、Bun 1.4.4、Rustが必要。Rust workspaceは1.88を指定し、デスクトップアプリは別途指定のtoolchainをrustupで導入するとREADMEに記載。セルフホストのDocker Compose手順も示されている。

## 実行条件

- デスクトップアプリはmacOS、Windows、Linux向け。セルフホストではDocker ComposeでCap Web等を起動し、公開環境ではCAP_URLとS3_PUBLIC_URLの設定および既定secretの置き換えをREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストの最短例は `git clone https://github.com/CapSoftware/Cap.git`、`cd Cap`、`docker compose up -d`。デスクトップ利用はcap.so/downloadから取得し、サインイン後にInstant ModeまたはStudio Modeを選ぶ手順がREADMEにある。

## 変更履歴

- 2026-12-05: 初回登録
