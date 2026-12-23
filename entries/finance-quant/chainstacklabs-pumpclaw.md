---
name: "pumpclaw"
genre: "finance-quant"
url: "https://github.com/chainstacklabs/pumpclaw"
flags: ["unverified"]
risk_notes: "READMEは学習目的で本番利用向けではないと明記し、エージェントが実資金を取引すると警告している。投稿の「$77から$2,418」「136 trades」「83% win rate」および自動取引の個別事例は独立検証されていない。READMEに記載の手順も実用・再現性は未確認。"
repo: "chainstacklabs/pumpclaw"
stars: 17
forks: 0
open_issues: 1
size_kb: 52
language: "Shell"
created: "2026-03-17"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 20
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2122938255888748677"]
fetched_at: "2026-12-23T20:30:59.328879+00:00"
---

# pumpclaw

## 出来ること

- 公式READMEによると、pumpfun-cliを使うエージェントスキル。pump.funやRaydium LaunchLabのボンディングカーブ、PumpSwap、Raydium CPMMでの売買、pump.funコインのローンチ、ウォレット管理などを扱う。dry-runと安全確認の仕組みを備えるとREADMEは説明している。

## 目的・背景

- Agent Skills標準に対応するエージェントからpump.funおよびRaydium LaunchLab関連の操作を行うためのスキル。READMEは学習目的とし、本番利用向けではないと明記している。

## 依存関係

- README記載の前提はuv、pumpfun-cli 0.4.0以降、Solana RPCエンドポイント。READMEはpumpfun-cliをuvで導入する手順を掲載している。

## 実行条件

- READMEの手順ではRPCを設定し、ウォレットを作成する。エージェントがパスワード入力なしで取引する場合は、環境変数PUMPFUN_PASSWORDを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: 1) `uv tool install git+https://github.com/chainstacklabs/pumpfun-cli.git` でCLIを導入。2) `npx skills add chainstacklabs/pumpclaw` でスキルを追加。3) `pumpfun config set rpc https://solana-mainnet.core.chainstack.com/YOUR_AUTH_TOKEN` と `pumpfun wallet create` を実行。4) 必要に応じてエージェント環境にPUMPFUN_PASSWORDを設定する。READMEによれば、スキルは取引前にコイン情報を確認し、`--dry-run`で取引をプレビューしてから送信する。

## 変更履歴

- 2026-12-23: 初回登録
