---
name: "Learning Character-Agnostic Motion for Motion Retargeting in 2D"
genre: "3d-motion"
url: "https://github.com/rundiwu/2D-Motion-Retargeting"
repo: "rundiwu/2D-Motion-Retargeting"
license: "MIT"
stars: 483
language: "Python"
created: "2019-01-02"
updated: "2022-06-21"
forks: 90
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48235
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象リポジトリはrundiwu/2D-Motion-Retargetingだが、READMEのcloneコマンドはChrisWu1997/2D-Motion-Retargetingを指している。対象版との関係はREADMEだけでは確定できない。 READMEの実行例・機能説明に対する独立した動作確認は未実施。READMEのclone先は対象リポジトリURL（rundiwu/2D-Motion-Retargeting）と異なる ChrisWu1997/2D-Motion-Retargeting を指定しているため、対象版との関係および記載手順のそのままの再現性は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135676810067333279"]
fetched_at: "2026-12-23T19:43:07.786063+00:00"
---

# Learning Character-Agnostic Motion for Motion Retargeting in 2D

## 出来ること

- 2Dポーズ系列から動作・骨格・視点の表現を扱い、複数動画の要素を組み合わせる予測や、動画間の補間を行うPyTorch実装。READMEは、付属の学習済みモデルと動画例を使った実行例を掲載している。

## 目的・背景

- 論文「Learning Character-Agnostic Motion for Motion Retargeting in 2D」（SIGGRAPH 2019）の実装として公開されている。

## 依存関係

- README記載はPython 3、PyTorch 0.4、requirements.txtの依存パッケージ。imageioにはffmpegが必要とされる。

## 実行条件

- READMEではLinux、CPUまたはNVIDIA GPUとCUDA CuDNNを前提条件として挙げる。独自動画ではOpenPoseで2D関節位置を抽出し、生成されたJSONファイルを入力する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ例では、依存関係をインストール後、付属動画・事前学習済みモデルを指定してpredict.pyを実行する。例: `python predict.py -n full --model_path ./model/pretrained_full.pth -v1 ./examples/tall_man -v2 ./examples/small_man -v3 ./examples/workout_march -h1 720 -w1 720 -h2 720 -w2 720 -h3 720 -w3 720 -o ./outputs/full-demo --max_length 120`。結果は出力フォルダに保存されるとREADMEは説明する。対象リポジトリのREADMEにあるcloneコマンドは別のGitHubリポジトリを指すため、そのままの取得手順としては確認できない。

## 変更履歴

- 2026-12-23: 初回登録
