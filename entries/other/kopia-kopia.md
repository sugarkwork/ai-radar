---
name: "Kopia"
genre: "other"
url: "https://github.com/kopia/kopia"
repo: "kopia/kopia"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にあるWindows・Mac・Linux対応と自動増分バックアップは、添付READMEでは確認できない。READMEはインストールと手順の案内先として公式ドキュメントを示しているが、その内容は今回確認していない。"
stars: 15129
forks: 846
open_issues: 967
size_kb: 34593
language: "Go"
created: "2015-12-19"
updated: "2026-12-09"
archived: false
commits_30d: 87
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/awe0_io/status/2121190973489512459"]
fetched_at: "2026-12-10T19:16:53.245855+00:00"
---

# Kopia

## 出来ること

- ファイルやディレクトリのスナップショットを作成し、バックアップと復元に使える。READMEは、暗号化、圧縮、重複排除、エラー訂正を機能として挙げている。保存先はローカル、ネットワークストレージ、各種クラウドに対応すると説明している。

## 目的・背景

- 重要なファイルやディレクトリを選んでバックアップするツール。READMEによると、マシン全体のイメージを作成する方式ではない。

## 依存関係

- Rclone経由で対応する保存先を使う場合は、Kopiaに加えてRcloneのダウンロードとセットアップが必要。Rclone対応は実験的で、すべての保存先での動作が確認されているわけではない。

## 実行条件

- CLI版とGUI版がある。クラウドやネットワーク上の保存先を使う場合、利用者が保存先を用意し、その料金を負担する必要がある。対応OSの詳細は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは公式インストールページとGetting Started Guideを手順の案内先として示している。具体的なセットアップ手順は添付READMEに含まれていないため、ここでは確認できない。

## 変更履歴

- 2026-12-10: 初回登録
