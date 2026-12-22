---
name: "PolyCrab"
genre: "finance-quant"
url: "https://github.com/DrunkTrader/polycrab"
repo: "DrunkTrader/polycrab"
license: "MIT"
stars: 3
language: "Rust"
created: "2026-10-18"
updated: "2026-11-06"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 539
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135080360077881846"]
fetched_at: "2026-12-22T00:19:52.599515+00:00"
---

# PolyCrab

## 出来ること

- 公式READMEによると、Polygonの`OrderFilled`取り込みとGammaの市場メタデータ参照、条件フィルター、割合・固定・適応型の注文サイズ設定、エクスポージャー上限、サーキットブレーカーを備える。注文は既定でシミュレーションされ、明示的に有効化するとEIP-712／L2認証を用いたCLOB注文を送信する。セッション内ポジションの管理とCLOBミッドポイントによるTP/SL監視、端末ダッシュボード、ヘッドレス実行にも対応すると説明されている。これはREADME記載の機能であり、収益性や実運用での有効性を示すものではない。

## 目的・背景

- Polymarketのコピー取引を行うためのRustツールキット。READMEは、シミュレーション注文を既定にしていると説明している。

## 依存関係

- README本文から具体的な依存関係は確認できない。

## 実行条件

- README本文には、必要なOS、Rustのバージョン、セットアップ条件の詳細は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはQuick start（`docs/QUICKSTART.md`）を案内しているが、その内容は添付資料に含まれていないため、具体的な手順は確認できない。ライブ注文はREADME上、明示的に有効化した場合の機能。まずシミュレーションモードを使うという投稿の助言は投稿者の記述であり、READMEの手順としては確認していない。

## 変更履歴

- 2026-12-22: 初回登録
