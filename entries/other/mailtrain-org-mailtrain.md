---
name: "Mailtrain"
genre: "other"
url: "https://github.com/Mailtrain-org/mailtrain"
repo: "Mailtrain-org/mailtrain"
license: "GPL-3.0"
stars: 5745
language: "JavaScript"
created: "2016-04-04"
updated: "2026-12-01"
forks: 708
open_issues: 119
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 32332
archived: false
flags: ["unverified"]
risk_notes: "README記載の導入例はCentOS 7／Ubuntu 18.04 LTSを対象としており、記載されたNode.js・MySQL/MariaDBの要件を含め、現在の環境での実用性や再現性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137625379690930187"]
fetched_at: "2027-01-01T21:38:00.526880+00:00"
---

# Mailtrain

## 出来ること

- ニュースレターの購読者リスト管理、リストのセグメント化、カスタム項目、MJML対応を含むメールテンプレート、レポート、トリガー型・RSSキャンペーンの自動化、複数ユーザーと権限管理に対応するとREADMEに記載。Zone-MTAを組み込んでいる。

## 目的・背景

- Mailtrain v2はNode.js製の自己ホスト型ニュースレターアプリ。v1からの全面的な書き直しであり、新規インストールが必要とREADMEに記載。

## 依存関係

- README記載の要件はNode.js v14以降、MySQL v8以降またはMariaDB v10以降。Docker Compose構成ではDockerとDocker Composeが必要。

## 実行条件

- 推奨最小ハードウェアは2 vCPU、4096 MB RAM。READMEにはCentOS 7またはUbuntu 18.04 LTS向けのHTTPS付き導入例、ローカル導入例、Docker Composeによる起動手順がある。HTTPS付き公開構成ではtrusted・sandbox・publicの3エンドポイントを用意し、HTTP/HTTPSのポート80/443を使用する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker Composeの場合、公式READMEの手順は、公式v2ブランチのdocker-compose.ymlを取得し、ファイルのあるディレクトリで `docker-compose up` を実行して起動する流れ。公開する場合はHTTPS対応のリバースプロキシとURLベース等の設定が別途必要。初期認証情報として `admin`:`test` が記載され、パスワード変更を求めている。

## 変更履歴

- 2027-01-01: 初回登録
