---
name: "Eliza"
genre: "agent-framework"
url: "https://github.com/elizaOS/eliza"
flags: ["unverified"]
risk_notes: "元投稿ではAIエージェント構築用として紹介されている。添付READMEの対象はEliza v4 on Vibestackの仕様ワークスペース。金融取引機能や収益性は確認できない。コミット数は取得上限の100件に達しており、期間内の総数は不明。"
repo: "elizaOS/eliza"
stars: 20007
forks: 5916
open_issues: 10942
size_kb: 2287360
language: "TypeScript"
created: "2024-07-09"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:07:24.751117+00:00"
---

# Eliza

## 出来ること

- Eliza v4のカーネル、エージェントホスト、デバイスイメージ、クラウドサービス、アシスタントプラグインの仕様を扱う。READMEでは、Chromiumのページリーダーと決定論的プランナーを使ったローカルのWebサイト操作検証を説明している。

## 目的・背景

- エージェントをデバイス上で動かし、クラウドが認証、課金、モデルアクセスを担う構成。仕様、Quintモデル、VibeLangとEffectの生成契約を管理する。

## 依存関係

- セットアップにはNode 26、pnpm 10.24.0、Dafny 4.11を使用する。Webサイト操作の検証には信頼できるvibestack-emulatorsのチェックアウトが別途必要。

## 実行条件

- Webサイト操作の検証ではエミュレーターとElizaを同じマシンで実行する。READMEによると、この検証に外部アカウントやモデルキーは不要。Androidパスワード復旧検証には画面ロックを設定したロック解除済みAndroid 15以降のテストエミュレーターを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Elizaのルートで以下を順に実行する。
```sh
pnpm install --frozen-lockfile
pnpm gen
pnpm check
pnpm verify
```
ブラウザー検証ではvibestack-emulators側で依存関係をインストールし、`pnpm start`を実行する。Eliza側で`VIBESTACK_EMULATORS_DIR`にそのディレクトリの絶対パスを設定し、`pnpm -s --filter @elizaos/os qa:twins gmail gcal --run eliza-demo --json`を実行する。

## 変更履歴

- 2026-12-23: 初回登録
