---
name: "Flowsint"
genre: "other"
url: "https://github.com/flowsint/flowsint"
repo: "flowsint/flowsint"
stars: 10416
forks: 1291
open_issues: 75
size_kb: 65403
language: "TypeScript"
created: "2025-01-31"
updated: "2026-12-12"
archived: false
license: "Apache-2.0"
commits_30d: 29
commits_90d: 33
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/charliejhills/status/2120851537505440070"]
fetched_at: "2026-12-20T23:43:15.259431+00:00"
---

# Flowsint

## 出来ること

- READMEによると、エンティティ間の関係をグラフで探索し、Enricherで情報を追加できる。DNS・WHOIS、IP・ASN、Webサイト、組織、暗号資産ウォレットなどの処理が列挙されている。実用性・再現性は未確認（unverified）。

## 目的・背景

- 倫理的なOSINT調査、情報の透明性と検証を目的とするオープンソースツール。利用前にETHICS.mdの責任ある利用に関する指針を確認する。

## 依存関係

- 導入にはDockerが必要。Linux/macOSのmake prodにはMakeを使用する。WindowsではDocker DesktopとGitを使用する。構成にはPostgreSQL、Neo4j、Redisが含まれる。

## 実行条件

- Linux/macOSとWindowsの手順がある。Windowsでは.envにAUTH_SECRETとMASTER_VAULT_KEY_V1を設定する。ネットワーク公開時はNEO4J_PASSWORDの変更とnginxのHost許可リスト設定が必要。信頼できるLAN外ではHTTPSが推奨される。初回ログイン時にアカウントを作成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のLinux/macOS手順は `git clone https://github.com/flowsint/flowsint.git`、`cd flowsint`、`make prod`。Windowsでは同様に取得し、`.env.example`を`.env`にコピーして指定の秘密値を設定する。`.env`をflowsint-api、flowsint-core、flowsint-appの各ディレクトリにコピーし、`docker compose -f docker-compose.prod.yml up -d`を実行する。

## 変更履歴

- 2026-12-20: 初回登録
