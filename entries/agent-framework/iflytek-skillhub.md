---
name: "SkillHub"
genre: "agent-framework"
url: "https://github.com/iflytek/skillhub"
repo: "iflytek/skillhub"
license: "Apache-2.0"
stars: 5592
language: "Java"
created: "2026-03-11"
updated: "2026-12-19"
forks: 785
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 86134
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134738166347370779"]
fetched_at: "2026-12-21T05:56:41.908197+00:00"
---

# SkillHub

## 出来ること

- SkillHubのREADMEでは、セルフホスト型のエージェントスキルレジストリとして、スキルの公開・バージョン管理、検索、CLI経由のインストールを提供すると説明されています。チーム／全体のnamespace、ロールと公開ポリシー、レビュー、監査ログも記載されています。これらはREADME上の機能説明です。

## 目的・背景

- チームが社内のエージェントスキルを共有し、ファイアウォール内で管理できる場所を提供することを目的として説明されています。

## 依存関係

- READMEはJava 21とReact 19を掲示しています。開発では`make dev-all`で起動できると説明されています。実際の依存バージョンや個別の構成要件は、ここに含まれるREADME本文からは確認できません。

## 実行条件

- READMEはDocker ComposeによるセルフホストとKubernetes向け案内を示しています。クイックスタートではシェルからruntimeスクリプトを実行してリリースイメージを起動します。公開URLの設定は本番向けに推奨され、再実行・更新時は既存のruntime homeを保持するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のリリースイメージによる起動例：
```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up
```
公開URLを設定する例：
```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --public-url https://skillhub.your-company.com
```
READMEでは既定で`latest`の安定版イメージを取得し、`--version edge`でmainの最新ビルドを選べると説明しています。

## 変更履歴

- 2026-12-21: 初回登録
