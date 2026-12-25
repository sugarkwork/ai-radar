---
name: "Flipt"
genre: "other"
url: "https://github.com/flipt-io/flipt"
flags: ["unverified"]
risk_notes: "READMEではOSS機能とPro機能が区別されているが、ライセンス名称・版の明記は確認できない。v2の説明を対象とし、v1には適用しない。 GitHub APIでライセンスを確認できていません。"
repo: "flipt-io/flipt"
stars: 4971
forks: 330
open_issues: 50
size_kb: 109235
language: "Go"
created: "2016-11-05"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 46
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136144874319593900"]
fetched_at: "2026-12-25T05:35:59.092859+00:00"
---

# Flipt

## 出来ること

- READMEによると、Flipt v2は機能フラグをGitリポジトリに保存し、変更履歴の確認、ブランチでの検証、環境別の管理ができる。SSEによるクライアントSDKへの更新配信も説明されている。GPG署名とマージ提案はPro機能。

## 目的・背景

- 機能フラグをコードとともに管理し、既存のGit・CI/CDワークフローに組み込むためのツール。開発、ステージング、本番の環境をGitのブランチやディレクトリなどで分離できると説明されている。

## 依存関係

- READMEではv2は既定で外部依存関係やデータベースを必要としない単一バイナリと説明されている。Docker方式にはDockerが必要。Vault等の外部シークレット管理はPro機能として記載されている。

## 実行条件

- 対象はFlipt v2。ローカルではインストール後にquickstartとserverを使用する。Docker例では8080と9000を公開する。nightlyビルドは本番利用に適さない可能性があるため、READMEは新機能や修正の試験用途を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順は `docker run --rm -p 8080:8080 -p 9000:9000 -t docker.flipt.io/flipt/flipt:v2`。ローカル方式ではREADME掲載のインストール手順に続いて `flipt quickstart`、`flipt server` を実行する。Git保存先などの設定例はREADMEのConfiguration Exampleを参照。

## 変更履歴

- 2026-12-25: 初回登録
