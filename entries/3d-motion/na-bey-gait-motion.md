---
name: "Gait Motion 0.1.0"
genre: "3d-motion"
url: "https://github.com/na-bey/gait-motion"
repo: "na-bey/gait-motion"
license: "MIT"
stars: 135
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 7
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 10
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135220478822228284"]
fetched_at: "2026-12-22T08:43:44.074632+00:00"
---

# Gait Motion 0.1.0

## 出来ること

- 架空の27関節骨格の歩き・小走り・歩きと小走りの切り替えをBVHとして生成し、接地や膝角度などのCSVも出力します。READMEの例ではBlenderにBVHを読み込み、骨格の動きをプレビューできます。作者は医療用の歩行解析には使えないと明記しています。足裏の圧力、靴の変形、水平滑り、筋力などは計算対象外です。

## 目的・背景

- 歩行・小走りの動きと関連する表を、標準ライブラリだけで生成するPython教材です。モデルや撮影データの読み込みはありません。付属の骨格は架空のもので、レンダリング用の体や靴は含まれません。

## 依存関係

- READMEによるとPython標準ライブラリのみを使い、通信やアカウントは不要です。

## 実行条件

- Python 3.10以降。展開先で `python3 -B generate.py --out example` を実行すると、exampleフォルダにwalk、run、mixのBVHとCSVが生成されます。READMEでは既存フォルダへの書き込みを避けるため、再生成時は別の出力名を指定するよう案内しています。Blenderでは毎秒30コマ、倍率0.01、前方−Z、上Y、開始1、クォータニオン、時間伸縮なしでBVHを読み込みます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以降の環境でリポジトリを展開し、そのフォルダへ移動します。
2. `python3 -B generate.py --out example` を実行します。
3. Blenderで新規シーンを開き、毎秒30コマに設定して、BVHを上記の読み込み設定でインポートします。
4. 出力された骨格の動きを確認します。別キャラクターへ適用する場合は、骨の対応づけと接地の再調整が必要です。

## 変更履歴

- 2026-12-22: 初回登録
