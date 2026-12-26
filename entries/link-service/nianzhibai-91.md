---
name: "91"
genre: "link-service"
url: "https://github.com/nianzhibai/91"
repo: "nianzhibai/91"
license: "MIT"
stars: 1667
language: "Go"
created: "2026-05-10"
updated: "2026-12-26"
forks: 390
open_issues: 6
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 74259
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Manorgw/status/2132757805626978464"]
fetched_at: "2026-12-26T10:46:11.896784+00:00"
---

# 91

## 出来ること

- 公式READMEによると、115、夸克、PikPak、123、联通、移动、光鸭、OneDrive、Google Drive、WebDAV、ローカル保存などをまとめて扱うプライベート動画サイト。主なクラウドストレージの原画302直リンク再生に対応し、サーバーの帯域使用を抑えると説明されている。Telegram連携、動画整理・重複排除、短動画の推薦機能も記載されている。

## 目的・背景

- READMEでは「你的私有视频站」（自分用のプライベート動画サイト）と説明し、個人でのプライベートな運用を想定している。投稿者は複数のクラウドストレージとローカルファイルを一元管理でき、302再生でサーバー帯域を節約できると紹介している。機能説明はリポジトリ作者の記載で、独立した動作検証ではない。

## 依存関係

- READMEには導入用のシェルスクリプト経由のインストールとDocker Composeによる導入方法が記載されている。追加の依存関係はREADMEの提示範囲からは確認できない。

## 実行条件

- README記載の一括インストールはLinux amd64 / arm64に対応。Docker Composeでの導入方法も掲載されている。導入後はサーバーの9191番ポートにアクセスして管理者アカウントを作成する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの一括インストール手順は、`sudo apt update && sudo apt install -y curl ca-certificates`を実行し、`https://raw.githubusercontent.com/nianzhibai/91/main/install.sh`から`install.sh`を取得して、`sudo bash install.sh`で起動する流れ。Docker Compose導入では、`91-docker.sh`を取得して`bash 91-docker.sh install`を実行する手順が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
