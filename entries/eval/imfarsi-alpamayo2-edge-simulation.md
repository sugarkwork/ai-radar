---
name: "Alpamayo 2 Edge Continuous Policy Evaluation"
genre: "eval"
url: "https://github.com/imFARSI/alpamayo2-edge-simulation"
flags: ["unverified"]
risk_notes: "READMEの取得範囲はインストールコマンド途中まで。完全な依存関係と実行コマンドは確認できない。T4での速度や精度維持は作者の主張。"
repo: "imFARSI/alpamayo2-edge-simulation"
stars: 8
forks: 4
open_issues: 0
size_kb: 35505
language: "Jupyter Notebook"
created: "2026-11-13"
updated: "2026-11-13"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tokufxug/status/2122867233114460584"]
fetched_at: "2026-12-23T09:38:39.276458+00:00"
---

# Alpamayo 2 Edge Continuous Policy Evaluation

## 出来ること

- 作者の説明では、PhysicalAI-AVの6カメラ映像と自車運動履歴を入力し、Alpamayo 2 Edgeの軌道候補、推論テキスト、BEVレーダー、速度・操舵曲率・推論遅延を可視化する。各時点で記録済みの観測に戻るため、誤差の累積や動的な衝突は評価できない。

## 目的・背景

- 単発推論を連続ログ上の再計画に拡張し、軌道候補と人間の走行記録の対応を調べる実験用テストベッド。閉ループ制御の評価は今後の課題とされる。

## 依存関係

- READMEはAlpamayo 2 Edge、PhysicalAI-AV、physical-ai-av SDK、transformersを挙げる。依存パッケージの完全な一覧とバージョンは取得範囲では不明。

## 実行条件

- READMEの要件はPython 3.12以上、CUDA対応GPU、モデルとデータセットへのアクセス権を持つHugging Faceトークン。ColabのT4 16GB向けノートブックも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのColabリンクから notebooks/alpamayo2_edge_continuous_simulation.ipynb を開く。ローカル導入は git clone https://github.com/imFARSI/alpamayo2-edge-simulation.git を実行し、cd alpamayo2-edge-simulation で移動する。以降のコマンドは取得範囲に全文がないため省略。

## 変更履歴

- 2026-12-23: 初回登録
