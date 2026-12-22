---
name: "Gitleaks"
genre: "other"
url: "https://github.com/gitleaks/gitleaks"
repo: "gitleaks/gitleaks"
stars: 32017
forks: 2498
open_issues: 609
size_kb: 5672
language: "Go"
created: "2018-01-27"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134178100535566490"]
fetched_at: "2026-12-22T12:50:01.270648+00:00"
---

# Gitleaks

## 出来ること

- Git履歴、ディレクトリ、ファイル、標準入力からパスワード、APIキー、トークンなどを検出する。検出結果はJSON、CSV、SARIFなどで出力できる。すべての秘密情報の検出を保証するものではない。

## 目的・背景

- コードに混入した秘密情報の発見に使う。Gitモードは git log -p のパッチを走査する。作者は機能追加を終了し、今後のリリースはセキュリティ修正のみと説明している。

## 依存関係

- Git履歴の走査にはGitを使用する。ソースからのビルドにはGoとmakeが必要。Homebrew、Docker、配布バイナリによる導入方法も記載されている。

## 実行条件

- 複数のOS向けにバイナリが配布されている。設定ファイルを指定しなければ既定設定を使用できる。アーカイブの再帰走査と追加のデコードは既定で無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのmacOS向け手順では brew install gitleaks で導入する。対象リポジトリに移動して gitleaks git --redact を実行する。ファイルを調べる場合は gitleaks dir --redact 対象パス を使う。

## 変更履歴

- 2026-12-22: 初回登録
