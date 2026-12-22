---
name: "MapAnything"
genre: "3d-motion"
url: "https://github.com/facebookresearch/map-anything"
repo: "facebookresearch/map-anything"
license: "Apache-2.0"
stars: 4145
language: "Python"
created: "2025-09-04"
updated: "2026-12-12"
forks: 321
open_issues: 7
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7452
archived: false
flags: ["unverified"]
risk_notes: "作者の説明に基づく機能・性能の記述であり、独立した実機検証は行っていない。重みは別途配布され、ライセンス条件はモデルごとに異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134939508508598576"]
fetched_at: "2026-12-21T16:39:21.718027+00:00"
---

# MapAnything

## 出来ること

- 公式READMEでは、画像・カメラ較正・姿勢・深度などを入力に、シーンのメートル尺度3D幾何を推定するエンドツーエンドのフィードフォワードモデルとして説明されている。multi-image SfM、multi-view stereo、単眼メートル深度推定、登録、深度補完など12超の再構成タスクを掲げ、VGGT、DUSt3R、MASt3Rなどのモデルを共通インターフェースで利用できるとしている。これらはREADME記載の機能説明であり、独立評価結果ではない。

## 目的・背景

- READMEはMapAnythingを、複数の3D再構成タスクに対応するオープンソース研究フレームワークと位置付けている。データ処理、学習、推論、プロファイリングを含む構成を提供すると説明している。

## 依存関係

- Python 3.12のconda環境を作成し、リポジトリで `pip install -e .` を実行する手順が掲載されている。追加の外部モデル対応などを含む任意依存関係は `pip install -e ".[all]"` で導入する。READMEはPyTorchやCUDAの特定バージョンを固定していないと明記している。

## 実行条件

- 推論例はPyTorchを使い、CUDAが利用可能ならCUDA、そうでなければCPUを選択する。事前学習モデル取得にはインターネット接続または事前に保存したHugging Face Hubキャッシュが必要。例では `facebook/map-anything` を読み込み、Apache 2.0モデルを使う場合は `facebook/map-anything-apache` を指定する。重みのライセンス条件はモデルにより異なるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本手順: `git clone https://github.com/facebookresearch/map-anything.git`、`cd map-anything`、`conda create -n mapanything python=3.12 -y`、`conda activate mapanything`、`pip install -e .`。画像推論では `MapAnything.from_pretrained("facebook/map-anything")` でモデルを読み込み、`load_images()` で画像を準備して `model.infer(views, ...)` を実行する。READMEの例は `memory_efficient_inference=True`、`use_amp=True`、`amp_dtype="bf16"` などを指定している。

## 変更履歴

- 2026-12-22: 初回登録
