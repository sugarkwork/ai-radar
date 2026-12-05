---
name: "HomeTube"
genre: "other"
url: "https://github.com/EgalitarianMonkey/hometube"
repo: "EgalitarianMonkey/hometube"
license: "AGPL-3.0"
stars: 1576
language: "Python"
created: "2025-09-15"
updated: "2026-11-24"
forks: 103
open_issues: 4
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 57
size_kb: 80918
archived: false
flags: ["unverified"]
risk_notes: "クッキー認証が品質・信頼性・アクセスを向上させるという説明はREADME上の作者の主張で、独立検証はしていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119851513170276480"]
fetched_at: "2026-11-25T21:12:24.573121+00:00"
---

# HomeTube

> 出典の確認日時: 2026-11-25 21:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、動画・プレイリストをダウンロードし、保存先へ自動整理するWeb UI。YouTubeなどの動画サービスに対応し、画質選択、プレイリスト同期、字幕埋め込み、クリップ切り出し、形式変換、音声抽出、SponsorBlock連携を案内している。Plex、Jellyfin、Embyなどのメディアサーバーで利用する構成を想定。これらはREADMEに記載された機能説明であり、個別環境での動作は確認していない。

## 目的・背景

- 自宅のメディアサーバーに、インターネット上の動画を取得して保存・整理するためのセルフホスト型Web UI。READMEは、HomeTubeの考え方を発展させた別プロジェクトContentにも言及しているが、この候補はHomeTubeリポジトリ。

## 依存関係

- READMEが明示する実行基盤はPython 3.11+とStreamlit 1.49+。動画取得にはyt-dlpの引数設定に対応すると記載。追加依存関係の全容は提示されたREADME抜粋では確認できない。

## 実行条件

- Docker Composeによる導入方法が案内されている。READMEはローカル実行でクラウド依存がないと説明している。動画サービスによってはクッキー認証の設定が推奨されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入案内に従いDocker Composeで起動し、Web UIで動画またはプレイリストのURLと保存先を指定してダウンロードする。具体的なコマンドや環境変数はREADMEから参照されているdocs/deployment.mdに記載されるが、その本文は今回の確認対象に含まれていない。

## 変更履歴

- 2026-12-05: 初回登録
