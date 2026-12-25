---
name: "Augur"
genre: "finance-quant"
url: "https://github.com/BruceLanLan/augur"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はAI株式分析として紹介するが、READMEは採点時に大規模言語モデルを呼び出さないと明記する。規則ベースの分析として記載した。 作者のバックテストでは6銘柄中4銘柄で共識に従う戦略が買い持ちに劣った。予測優位性は確認されていない。投稿にあるTelegram・飛書連携、定時分析、レーダー図は添付READMEの取得範囲では確認できない。"
repo: "BruceLanLan/augur"
stars: 727
forks: 119
open_issues: 1
size_kb: 227505
language: "Python"
created: "2026-04-07"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123430344875708750"]
fetched_at: "2026-12-25T03:41:01.231620+00:00"
---

# Augur

## 出来ること

- READMEによると、18種類の投資方針を明文化した規則で採点し、加重共識を表示する。採点に大規模言語モデルは使用しない。米国株、ETF、指数、暗号資産を扱う。中国本土株・香港株の時点分析は技術面の4規則のみを使用し、企業財務を使う14規則は棄権する。過去時点の分析、レポート出力、MCP接続にも対応すると説明されている。

## 目的・背景

- 公開された投資理念を規則として実装し、判断の根拠を追跡する研究補助。投資家本人の見解を示すものではない。作者はバックテストで買い持ちを上回らなかった結果も報告している。売買判断や利益保証の根拠にはできない。

## 依存関係

- Python 3.10以上、Git、pip、venv。データ取得には data extra の yfinance を使用する。MCPサーバーには mcp、PDF出力には export の追加依存を選択する。米国財務データのSEC EDGAR取得には連絡用メールアドレスを設定する。

## 実行条件

- READMEの環境有効化例はBash形式。Windows固有の手順は取得範囲に記載がない。実データ取得にはネットワークが必要。データ取得失敗時は WITHHELD (no data) と終了コード3を返すと作者は説明する。手動指標入力や合成データによるデモも用意されている。

対応言語: 分析説明、共識説明、ETF体検、レポートは既定で中国語。--lang en または AUGUR_LANG=en で英語出力を選択できる。（出典: https://github.com/BruceLanLan/augur）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/BruceLanLan/augur.git で取得し、cd augur で移動する。python3 -m venv .venv を実行し、source .venv/bin/activate で有効化する。pip install -e ".[data]" の後、augur analyze AAPL で分析する。過去時点の比較には augur timemachine AAPL --date 2024-12-02 --compare 2025-12-01 を使う。

## 変更履歴

- 2026-12-25: 初回登録
