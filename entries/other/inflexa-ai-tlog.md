---
name: "inflexa-ai/tlog"
genre: "other"
url: "https://github.com/inflexa-ai/tlog"
repo: "inflexa-ai/tlog"
license: "Apache-2.0"
stars: 1
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-28"
forks: 0
open_issues: 3
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 375
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。独立した実機検証は未実施。README記載の制約としてwitness cosignatureは未対応で、quorumがnone以外のpolicyはQUORUM_UNSUPPORTEDとなる。サイズ上限とWebCryptoのEd25519条件も利用時に確認が必要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137763060765143216"]
fetched_at: "2027-01-01T04:43:30.405088+00:00"
---

# inflexa-ai/tlog

## 出来ること

- RFC 6962のMerkle treeハッシュと包含・一貫性証明、およびC2SP形式のsigned-note、checkpoint、proof、policy、tilesを扱うTypeScriptライブラリ。ブラウザー、Node、Bunで動作するとREADMEに記載。proofファイル検証では成功時にcheckpointを返し、各検証失敗時は安定したcodeを持つTlogErrorをthrowする。

## 目的・背景

- 透明性ログで使う汎用形式を扱い、テキストのparseと信頼性の検証を分離する設計。READMEは、parse関数はテキストを読むだけで検証を行わず、verifyTlogProof、openCheckpoint、openNoteの返り値を信頼するよう説明している。

## 依存関係

- npmパッケージ名は@inflexa-ai/tlog。Ed25519署名にはWebCryptoが必要。WebCryptoにEd25519がない環境では検証に@noble/curvesを使用するとREADMEに記載。

## 実行条件

- README記載の対応環境はブラウザー、Node、Bun。サイズ処理は最大2^53−1まで。builderは葉数2^52+1までで、それを超えるとSIZE_UNSUPPORTED。非同期関数の引数はPromiseがsettleするまで変更しないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install @inflexa-ai/tlog で導入し、leafHash、parsePolicy、parseTlogProof、verifyTlogProofをimportする。README例ではparsePolicyでpolicyを作り、verifyTlogProof(parseTlogProof(text), leafHash(entry), policy)をawaitする。成功時はcheckpointを受け取り、検証失敗時はTlogErrorがthrowされる。

## 変更履歴

- 2027-01-01: 初回登録
