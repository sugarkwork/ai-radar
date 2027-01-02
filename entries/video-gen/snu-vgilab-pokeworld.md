---
name: "PokéWorld"
genre: "video-gen"
url: "https://github.com/SNU-VGILab/pokeworld"
repo: "SNU-VGILab/pokeworld"
license: "unknown"
language: "Python"
created: "2026-11-22"
updated: "2026-12-16"
forks: 1
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 694
archived: false
flags: ["unverified"]
risk_notes: "投稿の「31分間の動画生成」はREADME上でも著者が示すデモ説明で、独立検証ではない。README記載のPokéLogic評価値（パートナー想起31%から91%、履歴依存イベント1%から86%）は、同一バックボーン・データ・学習ステップの標準学習との比較として報告された値。コード・重み・録画データは非商用の研究・教育利用のみ。ゲームデータは配布されず、利用者自身のPokémon Emerald ROMが必要。 GitHub APIでライセンスを確認できていません。"
stars: 15
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Machinedelusion/status/2130025300520284203"]
fetched_at: "2027-01-02T10:26:21.904429+00:00"
---

# PokéWorld

## 出来ること

- プレイヤーのボタン入力からゲーム画面の各フレームを生成する動画世界モデル。READMEは、ゲームエンジンやエミュレーターなしで生成すると説明している。公開されたプレイ手順では、録画データを履歴として読み込み、物語に沿った操作での利用を想定している。

## 目的・背景

- 長いゲーム履歴に依存する内容を通常の動画世界モデルが保持しにくい課題に対し、PokéWorldは3段階の学習手順を提案する。READMEが報告するPokéLogicベンチマークでは、同じバックボーン・データ・学習ステップ数の標準学習に比べ、開始時に選んだパートナーの想起率が31%から91%、履歴依存のストーリーイベントのスコアが1%から86%に向上した。これらはREADMEに記載された著者側の評価結果。

## 依存関係

- Python 3.11、CUDA GPU、PyTorch系の実行環境が必要。セットアップ手順ではGatedDeltaNet-2を指定コミットから別途インストールする。データ再構築には利用者自身のPokémon Emerald ROMが必要で、ROMのSHA-256を検査する。

## 実行条件

- READMEの実行例は4プロセスで学習し、RTX A6000で評価する構成。9件のheld-outプレイスルーと評価用資材の再構築に約12.5 GPU時間、学習用73件の追加再構築に約70 GPU時間と記載。別GPUでは丸め誤差により判定が変わる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`pip install -e .`とREADME指定のGatedDeltaNet-2を導入する。Hugging Faceからモデルと録画データを取得し、手元のROMを指定して`scripts/regenerate.py`を実行。その後、`scripts/play.py --model checkpoints/pokeworld-gdn2 --data data --playthrough heldout-4 --tick 1200`でプレイを開始できる。評価は`scripts/evaluate.py`で実行する。

## 変更履歴

- 2027-01-02: 初回登録
