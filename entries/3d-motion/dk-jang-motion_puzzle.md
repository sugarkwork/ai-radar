---
name: "Motion Puzzle: Arbitrary Motion Style Transfer by Body Part"
genre: "3d-motion"
url: "https://github.com/DK-Jang/motion_puzzle"
repo: "DK-Jang/motion_puzzle"
license: "MIT"
stars: 125
language: "Python"
created: "2022-02-09"
updated: "2022-09-28"
forks: 16
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19604
archived: false
flags: ["unverified"]
risk_notes: "READMEでは定量評価がTodoとして残っています。デモ実行にはデータセットと事前学習済みパラメータの取得が必要です。README記載の機能・効果は独立実測していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136280781374853321"]
fetched_at: "2026-12-25T17:19:42.435428+00:00"
---

# Motion Puzzle: Arbitrary Motion Style Transfer by Body Part

## 出来ること

- BVH形式のcontentモーションを保ちながら、styleモーションの特徴を全身または脚・胴・腕などの部位へ転送する手法です。READMEには、異なるstyleを部位ごとに指定する例と、2つのstyle間を補間する例があります。出力はBVH形式です。

## 目的・背景

- 論文の概要では、部位ごとの局所的なスタイル編集、骨格トポロジーの維持、適応的正規化とattentionによる全身・局所のスタイル特性の転送を説明しています。また、スタイルラベルやモーションのペアを前提としない学習を掲げています。これらはREADMEおよび論文著者による説明で、独立実測ではありません。

## 依存関係

- README記載の要件はPyTorch 1.10以上、TensorBoard 2.9.0、NumPy 1.21.5、SciPy 1.8.0、tqdm 4.64.0、PyYAML 6.0、matplotlib 3.5.2です。

## 実行条件

- READMEの環境作成例はPython 3.8とcondaです。デモ実行にはデータセットと事前学習済みパラメータが必要です。READMEは学習に2枚のRTX 2080 Tiで約5〜6時間と記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてPython 3.8のconda環境を作り、PyTorchとrequirements.txtの依存関係を導入します。データセットと事前学習済みパラメータを用意した後、`python test.py --config ./model_ours/info/config.yaml --content <content.bvh> --style <style.bvh> --output_dir ./output`を実行します。部位別転送は`test_3bodyparts.py`で`--style_leg`、`--style_spine`、`--style_arm`を指定し、補間は`test_interpolation.py`で`--style1`、`--style2`、`--weight`を指定する手順がREADMEにあります。

## 変更履歴

- 2026-12-25: 初回登録
