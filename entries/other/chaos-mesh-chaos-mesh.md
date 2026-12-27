---
name: "Chaos Mesh"
genre: "other"
url: "https://github.com/chaos-mesh/chaos-mesh"
repo: "chaos-mesh/chaos-mesh"
license: "Apache-2.0"
stars: 8028
language: "Go"
created: "2019-09-04"
updated: "2026-12-26"
forks: 1072
open_issues: 383
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 78257
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136865371554754908"]
fetched_at: "2026-12-27T03:19:37.942521+00:00"
---

# Chaos Mesh

## 出来ること

- Kubernetesのワークロード、基盤、クラウドサービス、アプリケーションに対して、カスタムリソースで制御された障害注入を定義・実行・観察できる。READMEはPod、network、DNS、HTTP、I/O、time、stress、kernel、block device、JVM、物理マシン、AWS、Azure、GCPの障害種別を挙げている。Schedule、Workflow、StatusCheckによる定期実行、直列・並列ワークフロー、アプリケーションのヘルスチェックにも対応すると説明されている。

## 目的・背景

- 本番相当のシステムで障害への耐性や復旧を検証するためのKubernetesネイティブなカオスエンジニアリング基盤。投稿では、接続障害、サーバー過負荷、予期しない入力、復旧をテストする例として紹介されている。

## 依存関係

- Kubernetes APIとクラスタが前提。主要コンポーネントはChaos Controller Manager、ノード上のDaemonSetとして動作するChaos Daemon、実験を管理・観察する任意のChaos Dashboard。ノードやコンテナの操作を伴う障害ではChaos Daemonが使われる。

## 実行条件

- Kubernetes環境にインストールして利用する。READMEはHelmによる本番向けインストール、対応リリース・環境、ブラウザー上の2ノードKubernetesクラスタを使う試用環境を案内している。必要なKubernetes版、権限、各障害種別の詳細条件はREADME本文では特定されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ドキュメントの「Install Chaos Mesh using Helm」からクラスタへ導入し、「Run a Chaos experiment」の手順で実験を作成する。各障害種別の動作と設定は公式ドキュメントで確認する。READMEは個々の実験の具体的なマニフェストやコマンドまでは掲載していない。

## 変更履歴

- 2026-12-27: 初回登録
