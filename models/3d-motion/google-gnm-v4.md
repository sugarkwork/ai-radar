---
name: "Google GNM v4"
genre: "3d-motion"
url: "https://huggingface.co/google/gnm-v4"
model: "google/gnm-v4"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿者が述べる「Head重み53.8MB」とTiboを使った遷移の実測結果は公式資料で確認できないため、公式仕様・性能としては扱わない。Bodyは公式資料でもpreviewとされる。"
downloads: 0
likes: 113
created: "2026-12-15"
updated: "2026-12-21"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hiwise_aigc/status/2135555994466021702"]
fetched_at: "2026-12-23T03:46:30.826108+00:00"
---

# Google GNM v4

## 出来ること

- Googleの説明では、GNM Head v4は顔・頭部の3Dメッシュを、identity、expression、pose等のパラメータで制御するモデル。公式ページは頭部・皮膚のidentity 170成分、歯80成分、眼球3成分と、表情383成分を記載し、眼球・歯・舌を含む構成を説明している。GNM Body previewは全身・頭部・手を含むメッシュで、Headとは別のidentity係数を使う。GNM Predictionは画像・単眼動画からHeadのパラメータやメッシュを推定・フィッティングし、OpenXRの68表情blendshape、頭部姿勢、視線へ変換できるとGoogleは説明している。

## 目的・背景

- GNMはGoogleによるパラメトリックな3D人体モデル群。GNM Headの技術資料では、頭部・顔・首に加えて眼球、歯、舌を扱うモデルとして説明されている。Predictionは画像や動画から表情を含むGNM Headメッシュを得る推論・最適化の仕組みとして提供される。

## 収録ファイル

- 公式Hugging Faceモデルカードはv4.0のファイルとして gnm_body.npz、gnm_head.npz、gnm_openxr_head.npz を記載。GNM Predictionの公式READMEはGLRの729点ランドマークモデルとGMRの頭部パラメータ推定モデルを案内し、初回利用時にチェックポイントを取得してキャッシュすると説明している。

## 実行条件

- 公式READMEによるとgoogle-gnmはPython 3.12以上（Python 3.12、3.13でテスト）。Predictionの導入例はGitHubリポジトリをcloneし、pip install -e ".[predict-all]" を実行する手順。描画例ではMitsuba/Dr.Jit用LLVMが必要となる場合があり、動画例はPATH上のffmpegを必要とする。公式READMEはGNM ShapeのbackendとしてNumPy、JAX、PyTorch、TensorFlowを列挙している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式Prediction READMEの例では、GNMリポジトリをcloneしてPython 3.12環境に導入し、画像のランドマーク推定・GMR推定、動画フィッティングの各exampleを実行する。例: `python gnm/prediction/examples/run_landmarks_on_image.py --output=landmarks.png`、`python gnm/prediction/examples/run_gmr_on_image.py --output=gmr.png`、`python gnm/prediction/examples/fit_gnm_to_video.py --output=fit.mp4`。チェックポイントは初回使用時にHugging Faceから取得されると公式ページは説明している。

## 変更履歴

- 2026-12-23: 初回登録
