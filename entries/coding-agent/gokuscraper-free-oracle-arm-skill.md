---
name: "Free Oracle ARM Skill"
genre: "coding-agent"
url: "https://github.com/gokuscraper/free-oracle-arm-skill"
repo: "gokuscraper/free-oracle-arm-skill"
license: "MIT"
stars: 119
language: "Shell"
created: "2026-07-25"
updated: "2026-07-25"
forks: 10
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 271
archived: false
flags: ["unverified"]
risk_notes: "README記載の自動取得、通知、防回收などの機能・効果は作者の説明であり、独立した動作確認はしていない。Always Free の割当や実際の取得可否は時期・リージョン等に左右される可能性がある。READMEでは新政策として2026年6月以降の割当を記載しているが、ここではOracle公式条件との照合を行っていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/milesfroqx/status/2131803648292471000"]
fetched_at: "2026-12-27T09:32:58.494320+00:00"
---

# Free Oracle ARM Skill

## 出来ること

- Oracle Cloud Free Tier の Ampere A1 ARM インスタンス取得を支援するAI agent skillと、Linuxサーバーで動かす `grab_arm.sh` を提供する。READMEによると、スクリプトは OCI API で容量を照会し、空きがあればインスタンス作成を試み、Server酱経由で微信通知を送る。これらはREADMEに記載された機能説明で、独立した動作確認は未実施。

## 目的・背景

- READMEは、人気リージョンで `Out of host capacity` が起きることを背景に、手動で待機せず定期的に容量を再確認する用途を説明している。取得成功や待ち時間の短縮は確認されていない。

## 依存関係

- README記載の構成要素は OCI CLI/APIキー、継続稼働するLinuxサーバー、AIアシスタント、および微信通知に使う Server酱。READMEはLinux上でスクリプトを継続実行する必要があるとしている。バージョン要件はREADMEに記載なし。

## 実行条件

- Oracle Cloud Free Tier アカウントとLinuxサーバーが必要。READMEにはスクリプトが60秒ごとに OCI API を照会するとある。README記載の無料割当は Ampere A1 で2 OCPU・12 GBメモリ・200 GBストレージ（2026年6月以降の新政策との説明）。Oracle公式条件や実際のリージョン別提供状況はこの確認範囲では未照合。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、OpenClawは `clawhub install free-oracle-arm-skill`、Claude CodeやCursor等は `npx skills i gokuscraper/free-oracle-arm-skill`、openskillsは `npx openskills install gokuscraper/free-oracle-arm-skill` で導入する。手動導入では `free-oracle-arm-skill/` をプロジェクトの `.agents/skills/` に配置する。導入後、AIの案内に従ってOCI CLIとAPIキーを設定し、Linuxサーバー上でスクリプトを動かす手順がREADMEに示されている。

## 変更履歴

- 2026-12-27: 初回登録
