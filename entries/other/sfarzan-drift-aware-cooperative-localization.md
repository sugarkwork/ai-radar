---
name: "MAV群向けドリフト考慮型協調ローカライゼーション"
genre: "other"
url: "https://github.com/sfarzan/drift-aware-cooperative-localization"
repo: "sfarzan/drift-aware-cooperative-localization"
stars: 8
forks: 2
open_issues: 0
size_kb: 934
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2132291807048499376"]
fetched_at: "2026-12-26T21:04:33.596758+00:00"
---

# MAV群向けドリフト考慮型協調ローカライゼーション

## 出来ること

- READMEによると、GPSなしで飛行するMAV群の協調ローカライゼーション手法を実装したシミュレーションパッケージ。リンクごとにSE(3)上の基準フレーム変換とR³の並進ドリフトを推定し、情報重み付きのコンセンサスで共通フレームを融合する。シミュレーターと図を生成する4つの例を含む。README掲載の誤差値はリポジトリ内シミュレーターの結果であり、実機結果ではない。

## 目的・背景

- 各機体がGPSなしで個別のオドメトリ座標系を使うと、座標系間のずれとオドメトリのドリフトが共通フレームの推定を難しくする。READMEでは、一定の基準フレーム変換と時間変化する並進ドリフトを別々の状態として扱う論文手法を実装したものと説明している。

## 依存関係

- READMEには、シミュレーションパッケージの依存はNumPyとMatplotlibのみとある。

## 実行条件

- Python 3.10以降。パッケージをインストールする場合は `pip install -e .`。例はパッケージをインストールせず、NumPyとMatplotlibが利用可能な環境でも実行できるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone <repository-url>`、`cd drift-aware-cooperative-localization`、`pip install -e .`。三機体のドリフト例は `python examples/demo_three_agents.py` で実行する。READMEによると、各例は結果表を表示し、図をPNGとPDFで `figures/` に保存する。

## 変更履歴

- 2026-12-26: 初回登録
