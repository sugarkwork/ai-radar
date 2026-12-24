---
name: "TruffleHog"
genre: "other"
url: "https://github.com/trufflesecurity/trufflehog"
repo: "trufflesecurity/trufflehog"
license: "AGPL-3.0"
stars: 30316
language: "Go"
created: "2016-12-31"
updated: "2026-12-23"
forks: 2908
open_issues: 692
commits_30d: 65
commit_cadence: "daily"
commits_90d: 100
size_kb: 57674
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得範囲末尾が途中で切れているため、後半の機能・対応条件は未確認。検出器が分類できる認証情報の範囲、検証可能な種類、解析の対象範囲や効果はREADMEの記述に基づき、独立実測ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135745241059848239"]
fetched_at: "2026-12-24T05:25:47.388049+00:00"
---

# TruffleHog

## 出来ること

- 公式READMEによると、Git、チャット、Wiki、ログ、APIテスト基盤、オブジェクトストレージ、ファイルシステムなどから認証情報を探す。検出した情報の種類を分類し、分類可能な秘密情報について認証に使えるかを確認する機能も説明されている。また、JSONまたはSARIF形式で出力できる。これらはREADMEに記載された機能であり、独立した実測結果ではない。

## 目的・背景

- APIキー、データベースパスワード、暗号化秘密鍵などの認証情報の漏えいを発見し、利用可能な状態かを確認するためのツールとしてREADMEで紹介されている。

## 依存関係

- 導入方法はHomebrew、Docker、バイナリリリース、Goによるソースからの導入、インストールスクリプトから選べる。Docker利用時はDocker Engineが起動している必要がある。インストールスクリプトで署名検証する場合はCosignが必要。ソース導入例はGoを使う。

## 実行条件

- READMEにはmacOS向けHomebrew、Unix・Windows Command Prompt・Windows PowerShell向けDocker例、M1/M2 Mac向けのDocker例が掲載されている。個別のバイナリ対応OSや必要バージョンの詳細は、取得したREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitリポジトリの検出結果を検証済みのものに絞る例：`trufflehog git https://github.com/trufflesecurity/test_keys --results=verified`。GitHub組織の例：`trufflehog github --org=trufflesecurity --results=verified`。JSON出力はGitコマンドに`--json`を追加する。READMEにはDockerからテスト用リポジトリをスキャンする例もある。

## 変更履歴

- 2026-12-24: 初回登録
