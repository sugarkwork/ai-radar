---
name: "TradeMemory Protocol"
genre: "finance-quant"
url: "https://github.com/mnemox-ai/tradememory-protocol"
repo: "mnemox-ai/tradememory-protocol"
license: "MIT"
stars: 1545
language: "Python"
created: "2026-02-23"
updated: "2026-12-22"
forks: 182
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 10933
archived: false
flags: ["unverified"]
risk_notes: "READMEは、Hyperliquidの取得対象がアドレスの最近の約定に限られると説明している。取引上の有効性や利益は独立検証されていない。元投稿のシミュレーション成績と7エージェント構成は、このリポジトリのREADMEから確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/0x_Discover/status/2138586561788735736"]
fetched_at: "2026-12-31T15:34:03.429850+00:00"
---

# TradeMemory Protocol

## 出来ること

- READMEによると、取引履歴をローカルに記録し、過去の損失傾向や類似条件の取引をエージェントに提示するMCPサーバー。注文前のリスク確認や、Alpaca向けプレビュー機能のプロキシでポリシー違反注文を拒否する機能も説明されている。利益向上の効果は確認されていない。

## 目的・背景

- 作者は、固定的なブローカー側の制限だけでは本人の過去の取引傾向を考慮できない点を挙げ、取引履歴の記憶とポリシー評価を行うローカル優先の仕組みとして説明している。

## 依存関係

- READMEの接続例では`uvx`を使ってMCPサーバーを起動する。ソースからは`pip install -e .`、Dockerでは`docker compose up -d`と記載。プロキシ追加機能はPython 3.12以上。READMEで確認できない追加依存関係は不明。

## 実行条件

- READMEではHyperliquid同期はアドレス指定で公開約定を取得し、APIキー不要と説明。Alpaca同期には利用者自身のキーが必要。プロキシの例はAlpaca向けで、注文機能を利用する場合はブローカー接続が関わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は`pip install tradememory-protocol`、続いて`tradememory sync hyperliquid --address 0xYourAddress`で同期。Claude DesktopではMCP設定に`uvx`と`tradememory-protocol`を指定する。これはREADME上の手順であり、ここでは実行していない。

## 変更履歴

- 2026-12-31: 初回登録
