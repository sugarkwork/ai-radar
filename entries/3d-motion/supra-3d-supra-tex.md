---
name: "SUPRA-Tex"
genre: "3d-motion"
url: "https://github.com/Supra-3D/SUPRA-Tex"
repo: "Supra-3D/SUPRA-Tex"
license: "MIT"
stars: 1102
language: "Python"
created: "2026-10-14"
updated: "2026-12-18"
forks: 49
open_issues: 4
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 40
size_kb: 67762
archived: false
flags: ["unverified"]
risk_notes: "READMEはQwen材質モデルについて、参照先の利用条件を確認する必要があることを示している。MIT表示だけでは依存物やモデルを含む全体の商用利用条件を確定できないため、個別ライセンスの確認が必要。A100での推論時間は作者のリリースノート記載であり、独立実測ではない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Maxdkhye/status/2134311888687419417"]
fetched_at: "2026-12-20T07:21:02.742179+00:00"
---

# SUPRA-Tex

## 出来ること

- 公式READMEによると、単一画像からテクスチャ付き3Dアセットを生成し、参照画像の文字・模様・素材境界などを保つことを目指す。参照ビューのPBR材質を予測して表面に対応づけ、見えない領域を補完し、base color・metallic・roughnessのテクスチャを持つ再照明可能なGLBを出力する。対応するカメラ情報と材質観測データを用いて、既存メッシュにテクスチャを付ける機能もREADMEに記載されている。

## 目的・背景

- 単一画像の可視面にあるディテールを3D材質に反映し、見えない面を補完したPBRアセットを作ることを目的とする。READMEは補完にInterleaved Flow Transformerを使うと説明している。不可視領域は入力画像から直接確認できないため、生成結果の品質は個別に確認する必要がある。

## 依存関係

- README記載の前提はLinux、NVIDIA GPU、CUDA Toolkit 12.4（nvcc）、Git、C++コンパイラ。インストーラーはPython 3.10のConda環境、PyTorch 2.6.0、ネイティブCUDA拡張を用意する。画像から3Dへの処理ではMeta DINOv3のモデルアクセス承認が必要。RGB画像の前景抽出にRMBG-2を使う場合もアクセス承認が必要で、READMEは代替として公開BiRefNetを案内している。

## 実行条件

- READMEでは画像から3Dへの全工程をNVIDIA RTX 3090（24 GB）でテストしたとし、CPU offloadは自動で有効になると記載。推論速度は入力や設定などで変わりうる。作者のリリースノートにはresident service上のA100で512解像度が7〜8秒とあるが、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：`git clone https://github.com/Supra-3D/SUPRA-Tex.git`、`cd SUPRA-Tex`、`conda create -n supra-tex python=3.10 -y`、`conda activate supra-tex`、`python scripts/install_runtime.py --conda`。モデル準備では、承認済みアカウントでHugging Faceにログイン後、`python scripts/prepare_models.py`を実行する。続けて`python scripts/check_runtime.py`、`python scripts/run_example.py --output outputs/spiny_whelk_shell.glb`を実行する。独自の画像を使う例は`python scripts/run_example.py --input assets/metalwork_candle_jar.png --output outputs/metalwork_candle_jar.glb`。このRGB入力例にはRMBG-2またはBiRefNetが必要。README記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-20: 初回登録
