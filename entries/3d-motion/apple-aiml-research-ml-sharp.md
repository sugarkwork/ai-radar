---
name: "SHARP"
genre: "3d-motion"
url: "https://github.com/apple-aiml-research/ml-sharp"
repo: "apple-aiml-research/ml-sharp"
license: "unknown"
stars: 9531
language: "Python"
created: "2025-12-12"
updated: "2026-09-11"
forks: 705
open_issues: 75
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 189489
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードと公開モデルの利用前に別々のライセンスを確認するよう案内していますが、ライセンス本文は今回の資料に含まれておらず、利用条件は未確認です。速度・画質・評価指標の比較はREADMEに記載された著者側の報告で、独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135104771040194760"]
fetched_at: "2026-12-21T23:49:24.317197+00:00"
---

# SHARP

## 出来ること

- 単一の写真からシーンの3D Gaussian表現を生成し、その表現を使って近傍視点の高解像度画像をリアルタイムに描画できます。CLIでは入力画像フォルダから3DGS形式のPLYファイルを出力し、CUDA GPUがあればカメラ軌道に沿った動画も描画できます。これらの機能と速度・画質の評価は公式READMEに記載された説明です。

## 目的・背景

- 単一画像からのフォトリアリスティックな視点合成を目的とする研究ソフトウェアです。READMEによると、ニューラルネットワークの単一のfeedforward passで3D Gaussian表現のパラメータを推定します。

## 依存関係

- READMEはPython 3.13のconda環境を作成し、`pip install -r requirements.txt`を実行する手順を案内しています。個別の依存パッケージ一覧は今回の資料に含まれていません。

## 実行条件

- 3D Gaussianの予測はCPU、CUDA、MPSに対応するとREADMEに記載されています。`--render`による動画描画はCUDA GPUが必要です。モデルチェックポイントは初回実行時に自動ダウンロードされます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda create -n sharp python=3.13`で環境を作成します。2. 環境を有効にして`pip install -r requirements.txt`を実行します。3. `sharp --help`でインストールを確認します。4. `sharp predict -i /path/to/input/images -o /path/to/output/gaussians`を実行します。動画描画はCUDA GPU上で`sharp predict -i /path/to/input/images -o /path/to/output/gaussians --render`を実行します。

## 変更履歴

- 2026-12-22: 初回登録
