---
name: "Auramaur"
genre: "finance-quant"
url: "https://github.com/DarriEy/Auramaur"
flags: ["unverified"]
risk_notes: "READMEの機能・稼働状況の記述は作者による説明で、独立した実測ではない。実用性や再現性は未確認。作者は実現損益を研究結果として扱うよう注意している。"
repo: "DarriEy/Auramaur"
stars: 15
forks: 10
open_issues: 5
size_kb: 7689
language: "Python"
created: "2026-04-09"
updated: "2026-10-31"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135080360077881846"]
fetched_at: "2026-12-22T00:19:18.779200+00:00"
---

# Auramaur

## 出来ること

- 公式READMEによると、PolymarketとKalshiに接続し、市場をスキャンしてニュース等の情報を集め、Claudeに結果確率を推定させ、市場価格と比較して手数料控除後に優位性がある場合に取引する構成。確率校正、複数のリスクチェック、Kelly方式のポジションサイズ計算、取引所ごとの手数料調整などを備えると作者は説明している。これらの機能や効果はREADME上の説明であり、独立検証済みとは限らない。

## 目的・背景

- 作者は本ソフトを研究用の実験と位置づけ、金儲けの仕組みではないと説明している。ペーパートレードが既定で、ライブ資金の利用には段階的な条件がある。作者は実現損益を保証ではなく研究結果として扱うよう記載している。

## 依存関係

- READMEのQuickstartは`uv sync`による依存関係の同期を案内している。README本文には個別の依存パッケージ一覧は記載されていない。

## 実行条件

- READMEに記載されたQuickstartは、`.env.example`を`.env`へコピーして設定し、既定のペーパーモードで`auramaur run --hybrid`を実行する手順。`--agent`は単一のエージェント分析器を使う起動方法として説明されている。ライブ注文には環境変数`AURAMAUR_LIVE=true`、`config/defaults.yaml`の`execution.live: true`、注文ごとの`dry_run=False`の3条件が必要と記載。READMEはライブ取引が実資金を使うことも明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`uv sync`でインストールし、`.env.example`を`.env`へコピーして設定した後、`auramaur run --hybrid`を実行する。ペーパートレードが既定。WindowsとLinux/WSL間でチェックアウトを移動した場合は、既存の`.venv`を削除してから`uv sync`を再実行するようREADMEに案内がある。

## 変更履歴

- 2026-12-22: 初回登録
