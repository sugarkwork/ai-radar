---
name: "Stable Video 3D (SV3D)"
genre: "3d-motion"
url: "https://huggingface.co/stabilityai/sv3d"
model: "stabilityai/sv3d"
license: "other"
downloads: 0
likes: 778
created: "2024-03-18"
updated: "2024-07-10"
flags: ["unverified"]
risk_notes: "重みへのアクセスにはHugging Faceでの条件への同意が必要。商用利用はStability AIのライセンス条件を確認すること。生成した背面は推定であり、実物の形状を保証しない。HFのダウンロード数は追跡されていないため、測定値0を実利用件数と解釈できない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133947903924121732"]
fetched_at: "2026-12-23T10:01:11Z"
---

# Stable Video 3D (SV3D)

## 出来ること

- 単一の物体画像から576×576、21フレームの周回動画を生成する。SV3D_uはカメラ条件なし、SV3D_pは指定したカメラ経路に対応する。

## 目的・背景

- SVD Image-to-Videoを微調整した多視点合成モデル。著者の技術報告では、生成した視点を別の3D最適化工程に利用する。モデル単体の出力はメッシュではない。

## 収録ファイル

- 推論READMEはsv3d_u.safetensorsとsv3d_p.safetensorsを指定。推論コードはStability AIのgenerative-modelsリポジトリで提供される。

## 実行条件

- 公式推論リポジトリのPython環境とPyTorch等の依存関係を使用する。単一物体を白背景に配置した画像が推奨される。重み取得時にHFのアクセス条件への同意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEに従い環境を構築し、対応する重みをcheckpoints/に配置する。リポジトリ直下で `python scripts/sampling/simple_video_sample.py --input_path <path/to/image.png> --version sv3d_u` を実行する。経路指定版は `--version sv3d_p --elevations_deg 10.0` を使用できる。動的経路には21個の仰角と昇順の方位角を指定する。

## 変更履歴

- 2026-12-23: 初回登録
