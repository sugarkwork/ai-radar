---
name: "Meltano"
genre: "other"
url: "https://github.com/meltano/meltano"
repo: "meltano/meltano"
license: "MIT"
stars: 2711
language: "Python"
created: "2021-06-21"
updated: "2026-12-26"
forks: 291
open_issues: 174
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 161646
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137194294767141354"]
fetched_at: "2026-12-27T23:32:37.227283+00:00"
---

# Meltano

## 出来ること

- 公式READMEでは、Meltanoを宣言的でコード中心のデータ統合エンジンと説明し、複数ツールにまたがるデータプラットフォームやデータワークフローの構築を案内している。Meltano HubからプラグインやSinger taps/targetsを探し、追加したプラグインをMeltanoで利用できると記載。READMEは600以上のAPI・データベースへの対応をうたっているが、個々の連携先や実用性はここでは検証していない。

## 目的・背景

- READMEは、独自のAPI連携を作成・保守・拡張する負担を減らし、データや機械学習を使う製品のための連携を構築する用途を掲げている。これはプロジェクト作者側の説明。

## 依存関係

- READMEには、Dockerイメージのslim版とfull版が案内されている。slim版はクラウドストレージ対応を含み、full版は全データベースコネクターとビルドツールを含むとの説明。個別のプラグインや構成に必要な依存関係はREADMEだけでは特定できない。

## 実行条件

- READMEはインストールガイドへの案内とDockerイメージの利用例を掲載している。Docker例では `docker run --rm meltano/meltano:latest-slim --version` および `docker run --rm meltano/meltano:latest --version` を示す。OS別の要件や詳細な環境条件はREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う場合、README掲載の例として `docker run --rm meltano/meltano:latest-slim --version` を実行する。データワークフローの構築手順はREADMEからリンクされた公式インストールガイドおよびGetting Startedガイドを参照。

## 変更履歴

- 2026-12-27: 初回登録
