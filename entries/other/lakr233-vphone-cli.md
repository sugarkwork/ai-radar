---
name: "vphone-cli"
genre: "other"
url: "https://github.com/Lakr233/vphone-cli"
repo: "Lakr233/vphone-cli"
license: "MIT"
stars: 17117
language: "Swift"
created: "2026-02-26"
updated: "2026-11-26"
forks: 2000
open_issues: 18
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 75248
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2120320352064844273"]
fetched_at: "2026-11-30T22:15:26.500251+00:00"
---

# vphone-cli

## 出来ること

- Apple Silicon Mac上で、AppleのVirtualization.frameworkとPCC research virtual machinesを使ってiOSを動かす。READMEでは、セキュリティ調査、リバースエンジニアリング、デバッグ向けとしている。

## 目的・背景

- 仮想iPhone環境を使ったiOSの調査・デバッグを目的とする。プロジェクトは暗号資産やトークンを発行・承認しておらず、名称を利用した発行や勧誘は詐欺だとREADMEで告知している。

## 依存関係

- READMEによるとAppleのVirtualization.frameworkとPCC research virtual machinesを利用する。詳細な依存条件は公式ドキュメントのManualを参照。

## 実行条件

- Apple Silicon Macが対象。初回VM作成やホスト設定を含む要件は公式Quick StartとManualに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、コーディングエージェントを使う場合の導入手順として、最新のnotarized vphone-launchpadを入手し、vphone-launchpad-cliをPATHに追加し、Launchpadの系列に合うVPhone.bundleを導入した後、`vphone-launchpad-cli status`を確認するよう案内している。notarized版がすべてのリリースにあるわけではないとも記載。ホストのセキュリティ設定変更やVM作成前の確認を含む具体的手順はREADME掲載のプロンプトと公式ガイドを参照。

## 変更履歴

- 2026-12-04: 初回登録
