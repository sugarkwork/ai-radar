---
name: "Traktor"
genre: "other"
url: "https://github.com/apistol78/traktor"
repo: "apistol78/traktor"
license: "MPL-2.0"
stars: 600
language: "C++"
created: "2015-01-07"
updated: "2026-12-31"
forks: 26
open_issues: 10
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 1261044
archived: false
flags: ["unverified"]
risk_notes: "READMEがビルド手順を別資料へ案内しており、その資料は今回の入力に含まれていないため、具体的な依存関係と詳細な実行条件は未確認。Android・iOSはREADMEで公式テスト対象外とされている。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126269804600553797"]
fetched_at: "2027-01-01T08:04:06.782820+00:00"
---

# Traktor

## 出来ること

- 公式READMEによると、TraktorはC++製の3Dゲームエンジン。エディターから接続中のターゲットへワンクリックでデプロイ・実行・デバッグでき、起動中のゲームへアセットをホットリロードできると説明されている。エディターにはAI連携用のMCPサーバーがあり、プロジェクトのデータベースで公開されているシェーダーグラフ、エンティティ、シーン、テクスチャなどの作成・検索・更新に対応すると記載。Luaスクリプトのデバッガーとプロファイラーも備える。

## 目的・背景

- READMEは、低メモリ・低ストレージ使用量とプロジェクトごとのカスタマイズ性を重視したツールキットとして説明している。これらの性能・設計上の評価はリポジトリ作者による説明で、独立した実測結果は提示されていない。

## 依存関係

- READMEにはビルド手順への案内があるが、依存関係の一覧は入力されたREADME本文に記載されていない。

## 実行条件

- READMEではWindowsとLinuxをフルサポート対象としている。AndroidとiOS向けビルドもあるが、公式テスト対象ではないと記載。Windows向けインストーラーとポータブルZIP、Linux x64向けポータブルアーカイブのナイトリービルドが案内されている。ビルドの詳しい手順は別資料へのリンク先にあり、今回の入力では未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Prebuilt binaries」からGitHub Releasesへ進み、利用環境に対応するビルドを選ぶ。READMEによるとナイトリービルドはmasterから毎晩作成される自動ビルドで、未テスト。ソースからビルドする場合はREADMEが案内するWindowsまたはLinuxのビルド手順を参照する。

## 変更履歴

- 2027-01-01: 初回登録
