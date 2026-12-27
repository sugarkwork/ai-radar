---
name: "4K4World"
genre: "3d-motion"
url: "https://github.com/weiyixue999/4K4World"
repo: "weiyixue999/4K4World"
stars: 139
forks: 5
open_issues: 3
size_kb: 482173
language: "Python"
created: "2026-11-24"
updated: "2026-12-07"
archived: false
license: "unknown"
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
flags: ["unverified"]
risk_notes: "README記載の速度・品質はプロジェクト側の説明で、独立した実測結果ではありません。モデル重みと依存する第三者モデルのライセンス条件は、このREADME抜粋からは確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131512600550674672"]
fetched_at: "2026-12-27T15:02:17.444099+00:00"
---

# 4K4World

## 出来ること

- 3〜9枚の入力画像（5枚推奨）から正面向きの3D Gaussian sceneを再構成し、4K解像度でレンダリングする推論コードとモデル重みを提供。未ポーズ画像ではカメラ姿勢・内部パラメータを自動推定できます。FoV拡張は`expand`、`folded`、`three-base`の各モードを選べます。約2秒という速度はREADMEに示されたプロジェクト側の記述で、独立実測ではありません。

## 目的・背景

- 少数の写真から高解像度の正面向き3Dシーンをフィードフォワード方式で再構成する研究プロジェクトです。READMEではシーンごとの学習を不要と説明しています。

## 依存関係

- READMEの検証済み環境はPython 3.10、PyTorch 2.6、CUDA 12.4、CUDA対応NVIDIA GPU。環境スクリプトが疎畳み込みとGaussian rasterizationの依存関係を導入します。既定の推論ではUniMatchとDA3を取得し、COLMAPが失敗した場合にDA3を使用します。

## 実行条件

- README記載の検証済み構成はCUDA対応NVIDIA GPUを含みます。入力は3〜9枚を推奨し、カメラの光軸ヨー角は中央ビュー基準で−35°〜+35°、全体のヨー角幅は70°未満を推奨。画像は16:9横長が推奨ですが、他の縦横比も利用可能と説明されています。中心からずらしてクロップした画像はposed/unposedどちらも非対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `bash support/environment/install_4k_environment.sh`、`conda activate 4k4world`、`python -m pip install -e . --no-deps`、`python support/environment/verify_4k_environment.py`を実行。続けて`python support/download_weights.py`と`python support/download_pretrained.py`で重みを取得し、画像フォルダーを指定して`python infer.py --input /path/to/images --output outputs/example`を実行します。これはREADMEに記載された手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-27: 初回登録
