---
name: "GO Feature Flag"
genre: "other"
url: "https://github.com/thomaspoignant/go-feature-flag"
repo: "thomaspoignant/go-feature-flag"
license: "MIT"
stars: 2176
language: "Go"
created: "2020-12-11"
updated: "2027-01-01"
forks: 245
open_issues: 36
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 294663
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137550387003494503"]
fetched_at: "2027-01-02T00:25:36.110986+00:00"
---

# GO Feature Flag

## 出来ること

- OpenFeatureを利用した複数言語向けのfeature flag機能を提供し、HTTP・S3・Kubernetesなどに置いた設定ファイルをJSON・TOML・YAML形式で扱う。ユーザーを対象にするルール、flag間の依存、A/B実験、段階的ロールアウト、更新スケジュールを設定できる。評価データの出力先としてS3、Google Cloud Storage、ファイル、Kafkaなどが記載されている。これらはREADMEに記載された機能であり、ここでは独立した実動作確認を示さない。

## 目的・背景

- feature flagをアプリケーションに導入するための軽量なオープンソース実装として説明されている。元はGo専用として設計され、OpenFeature標準化に伴い、ホスト可能なrelay proxy経由で複数言語から利用できる構成になったとREADMEにある。

## 依存関係

- READMEのGetting startedではrelay proxyとOpenFeature SDKを使う構成を案内している。具体的なSDK依存パッケージは利用言語により異なる。

## 実行条件

- relay proxyをホストし、OpenFeature SDKから接続する構成がREADMEに示されている。README抜粋には網羅的なOS・バージョン要件の記載はない。

対応言語: READMEはrelay proxy経由で複数言語を利用可能とし、対応言語一覧はSDKドキュメントへのリンクで案内している。添付本文には一覧の内容がないため、具体的な言語名は未確認。（出典: https://github.com/thomaspoignant/go-feature-flag）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting startedに従い、feature flag設定ファイルを作成し、relay proxyの設定ファイルを用意してproxyを導入する。利用言語のOpenFeature SDK依存を追加し、クライアントを初期化してflagを評価する。具体的なコマンドや言語別コードはREADMEの該当節を参照。

## 変更履歴

- 2027-01-02: 初回登録
