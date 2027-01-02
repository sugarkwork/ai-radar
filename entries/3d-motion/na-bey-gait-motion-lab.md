---
name: "gait-motion-lab"
genre: "3d-motion"
url: "https://github.com/na-bey/gait-motion-lab"
repo: "na-bey/gait-motion-lab"
license: "MIT"
stars: 80
language: "Python"
created: "2026-12-21"
updated: "2026-12-23"
forks: 11
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 93
archived: false
flags: ["unverified"]
risk_notes: "筋の強弱は演出値で、READMEは実測資料への一致や診断・個人の筋力評価を目的としていないと説明している。体格例は創作であり、標準値ではない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Jackmudr/status/2138140272525713640"]
fetched_at: "2027-01-02T08:19:36.104643+00:00"
---

# gait-motion-lab

## 出来ること

- 水平な床での直進歩行・走行を1周期ずつ生成し、骨格、身体重心、足圧中心（CoP）、床反力、関節角、筋の模式経路を同じコマで見比べられる。架空の5体格について歩行と走行を用意。ビューアで視点、グラフ、接地状態、関節・筋の表示を切り替えられる。HTML、JSON、CSV、BVHを出力する。

## 目的・背景

- 歩行・走行の各コマにおける左右の床反力や身体の指標を追い、力学上の寄与や動きの条件を観察するローカル教材。READMEは、実測資料への一致や診断・個人の筋力評価を目的とするものではないと説明している。

## 依存関係

- READMEによるとPython 3.9以降の標準機能を使用し、追加パッケージ、Blender、人体モデル、サーバー、通信は不要。

## 実行条件

- Python 3.9以降。リポジトリをクローンするかGitHubからZIPを展開し、`generate.py` のあるフォルダで `python3 -B generate.py --out ../first-demo` を実行する。生成された `first-demo/index.html` をブラウザで開く。既存フォルダを出力先にすると書き出しを停止する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python3 -B generate.py --out ../first-demo` を実行する。2. `first-demo/index.html` をブラウザで開く。3. グラフや視点、接地表示、関節・筋の表示を切り替えて観察する。設定例は `python3 -B generate.py --profile F01 --posture 1 --out ../head-forward`。

## 変更履歴

- 2027-01-02: 初回登録
