---
name: "Trivy"
genre: "other"
url: "https://github.com/aquasecurity/trivy"
flags: ["unverified"]
risk_notes: "元投稿はTrivyがクラウド環境の設定をスキャンすると述べていますが、READMEの対象一覧に「cloud setup」は明記されていません。READMEに記載された機能と実行例を掲載しています。"
repo: "aquasecurity/trivy"
stars: 41317
forks: 1121
open_issues: 403
size_kb: 950856
language: "Go"
created: "2019-04-11"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 63
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2135740651257921700"]
fetched_at: "2026-12-23T20:31:36.407033+00:00"
---

# Trivy

## 出来ること

- 公式READMEによると、Trivyはコンテナイメージ、ファイルシステム、リモートGitリポジトリ、仮想マシンイメージ、Kubernetesをスキャン対象とし、OSパッケージや依存関係、既知の脆弱性、IaCの問題や設定ミス、機密情報やシークレット、ソフトウェアライセンスを検出対象とします。

## 目的・背景

- 公式READMEでは、Trivyをセキュリティ上の問題を検出する包括的なスキャナーとして紹介しています。元投稿者は、攻撃者が最初に探すものを検出する無料ツールの一つとして紹介しています。この説明は投稿者の主張です。

## 依存関係

- READMEに依存関係の記載はありません。

## 実行条件

- READMEにはHomebrew、Docker、配布バイナリなどの導入方法例があります。具体的なOSや必要環境は、ここに与えられたREADME本文では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、ファイルシステムを脆弱性・シークレット・設定ミスについてスキャンするコマンドは `trivy fs --scanners vuln,secret,misconfig myproject/` です。対象を自分のプロジェクトに置き換えて実行します。実行結果や実用性は独立確認していません。

## 変更履歴

- 2026-12-23: 初回登録
