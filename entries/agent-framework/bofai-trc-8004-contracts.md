---
name: "trc-8004-contracts"
genre: "agent-framework"
url: "https://github.com/BofAI/trc-8004-contracts"
flags: ["unverified"]
risk_notes: "READMEは本番展開前の専門監査を推奨している。高スループット・低手数料の定量的な裏付けはREADMEにない。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "BofAI/trc-8004-contracts"
stars: 24
forks: 7
open_issues: 1
size_kb: 201
language: "Solidity"
created: "2026-03-02"
updated: "2026-10-22"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/EdrinValecrest/status/2122894441119633428"]
fetched_at: "2026-12-23T12:32:48.970325+00:00"
---

# trc-8004-contracts

## 出来ること

- READMEによると、TRON上でエージェントのTRC-721身份登録、支払いウォレットの署名検証、フィードバックと評判管理、第三者検証の要求・結果記録を行う参照実装。

## 目的・背景

- AIエージェントの識別、評判、検証を共通のオンチェーン規格で扱うための実装。IdentityRegistry、ReputationRegistry、ValidationRegistryの3契約で構成される。

## 依存関係

- Node.js ^22.23.4 または ^24.22.1、pnpmまたはnpm、Solidity 0.8.25。テストにはHardhatまたはFoundryを使用。TRON展開にはSunhat、RPC URL、展開者の秘密鍵が必要。

## 実行条件

- READMEの既定Node.jsは22.23.4。TRON向け展開時は.envにTRON_PRIVATE_KEYとTRON_RPC_URLを設定する。READMEにはMainnet、Nile、Shastaの契約アドレスが掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、nvm利用時に `nvm install`、`nvm use` を実行し、`npm install` または `pnpm install` で依存関係を導入する。`npm run compile` でビルドし、`npm test` または `npm run test-foundry` でテストする。展開には別途設定が必要。

## 変更履歴

- 2026-12-23: 初回登録
