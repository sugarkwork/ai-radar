---
name: "Edge0"
genre: "model-serving"
url: "https://github.com/Edge0-AI/Edge0"
repo: "Edge0-AI/Edge0"
license: "Apache-2.0"
stars: 11907
language: "C++"
created: "2026-09-08"
updated: "2026-12-01"
forks: 1871
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 55880
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるピーク約29GB、80 token/s超、256Kコンテキスト、GPQA-Diamond 90.4、アカウント不要・利用制限なしという条件は、提供されたREADMEでは確認できない。README記載の145Bモデルの性能値はRTX 5090 Dでの121.2 tok/sで、測定条件が異なる可能性がある。投稿のEdge0 App配布手順もREADMEでは確認できない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/RoundtableSpace/status/2121162400586244358"]
fetched_at: "2026-12-10T11:19:51.343434+00:00"
---

# Edge0

## 出来ること

- Edge0は、一般向けハードウェアで大規模な疎モデルをローカル実行するためのオープンソース推論フレームワーク。145B・120Bモデルは`edge0-infer serve`でサーバーとして、`edge0-infer chat`でチャットとして実行する構成がREADMEに記載されている。READMEは145B Q3_KについてRTX 5090 D 24 GBで121.2 tok/sのagent decodeを掲げているが、投稿の数値とは測定条件が同一か確認できない。

## 目的・背景

- 大規模な疎モデルをコンシューマー向けハードウェアで動かすことを目的とする。READMEによると、最新の145B・120BモデルはQwen3.8-Flash-Next由来のlatent MoEモデルで、4-bitで学習されている。

## 依存関係

- 145B・120Bモデルはedge0-strataを利用する。READMEはedge0-strataをStrataのforkと説明している。

## 実行条件

- README記載の145B・120Bモデルは、LinuxまたはWindowsではCUDA 13対応のNVIDIA GPU、macOSではApple Silicon上のMetalに対応する。モデルやエンジンにより対応環境が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは`edge0-infer serve`または`edge0-infer chat`から145B・120Bモデルを起動する方法が案内されている。具体的なインストール・モデル取得手順は提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-10: 初回登録
