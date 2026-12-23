---
name: "StatLite"
genre: "other"
url: "https://github.com/PVRLabs/statlite"
repo: "PVRLabs/statlite"
license: "MIT"
stars: 355
language: "Go"
created: "2026-07-14"
updated: "2026-12-23"
forks: 10
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7587
archived: false
flags: ["unverified"]
risk_notes: "投稿時点の星数は352と記載されているが、2026-12-23に取得された候補データでは355。星数は変動する。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135373564660367665"]
fetched_at: "2026-12-23T01:32:54.707654+00:00"
---

# StatLite

## 出来ること

- VPSや小規模サーバー向けのセルフホスト型監視ツール。Spring Boot Actuatorなどのメトリクスエンドポイントをポーリングし、メトリクスをローカルのSQLiteに保存して履歴チャートを表示する。統合先に応じてアプリのヘルス、トラフィック、レイテンシ、CPU、メモリを収集する。READMEはアイドル時のメモリ使用量を約15 MiBとしている。

## 目的・背景

- リソース制約のあるサーバーで、PrometheusやGrafanaを使わずに、定義済みのアプリケーション・ホスト指標と組み込みチャートを利用することを目的としている。READMEは、分散時系列データベースを必要とする用途とは機能や制約が異なるとして、監視方式の比較資料を案内している。

## 依存関係

- 単一のGoバイナリとローカルSQLiteストレージを使用する。READMEには外部監視SaaSへの継続的なメトリクス送信を行わないとある。アプリ監視では対象アプリ側に利用可能なメトリクスエンドポイントが必要で、Spring BootではActuatorを利用する。

## 実行条件

- macOSまたはLinuxではインストーラーまたはHomebrewで導入でき、Windows向けガイドもある。Docker公式イメージはlinux/amd64とlinux/arm64に対応。README記載の標準ポーリング間隔30秒・保持期間90日では、5アプリ分のディスク使用量は約1.2 GiBとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/PVRLabs/statlite/main/install.sh | sh` または `brew install pvrlabs/tap/statlite` で導入する。Spring Bootの場合、Actuatorのhealthとmetricsを公開した状態で `statlite inspect '<アプリのURL>' --create-config ./spring.yaml` を実行し、生成された設定で `statlite --config ./spring.yaml` を起動する。外部からダッシュボードへ接続する場合は、READMEはSSHトンネルを案内している。

## 変更履歴

- 2026-12-23: 初回登録
