---
name: "Apple Depth Pro 2 H+ (DepthPro2-H)"
genre: "3d-motion"
url: "https://huggingface.co/apple/DepthPro2-H"
model: "apple/DepthPro2-H"
license: "other"
flags: ["unverified"]
risk_notes: "投稿者の品質評価は独立に検証されていない。H+は872Mパラメータで、配布重みは3.49 GB。公式モデルカードはApple Machine Learning Research Model Licenseに基づく非商用の科学研究・学術開発用途と説明している。実用時の性能はハードウェアや入力条件に依存する。"
downloads: 6301
likes: 43
created: "2026-11-05"
updated: "2026-11-20"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SlipperyGem/status/2124449655899754923"]
fetched_at: "2026-12-15T08:40:08Z"
---

# Apple Depth Pro 2 H+ (DepthPro2-H)

## 出来ること

- Appleのモデルカードは、通常のカメラ画像や動画から各ピクセルのメートル単位の深度を推定するモデルと説明している。H+は872Mパラメータ。シャープな物体境界や動画フレーム間の一貫性も説明されているが、これは提供元の説明であり、投稿者の「すごく良い」という評価も独立した比較結果ではない。

## 目的・背景

- Appleは、画像・動画のネイティブ解像度で密なメートル単位の深度を推定するモデルとして公開している。投稿者はDepth Pro 2 Sharpを高く評価し、すぐに切り替えると述べている。

## 収録ファイル

- 対象リポジトリにはREADME.md、LICENSE、config.json、model.safetensorsが掲載されている。safetensorsの配布サイズは3.49 GB。

## 実行条件

- 公式の画像例はPython、PyTorch、huggingface_hub、safetensorsを使用し、bfloat16でモデルを読み込み、CUDAデバイスへ配置する。焦点距離情報がない場合に使う共通の焦点距離推定器 apple/DepthPro2-focal の重みも取得する。掲載のベンチマークはNVIDIA B200、bfloat16、PyTorch eager modeでの測定であり、他の環境の速度・メモリ量を示すものではない。重みの利用条件は非商用の科学研究・学術開発用途。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では `pip install "git+https://github.com/apple-aiml-research/ml-depth-pro-2"` で実装を導入し、`DepthPro2.from_pretrained("apple/DepthPro2-H", precision=torch.bfloat16)` でモデルを読み込む。続いて焦点距離推定器の重みを取得・読み込み、モデルをCUDAへ配置して画像を正規化し、`model.infer(..., f_px=f_px)["depth"]` で深度マップを得る。これは公式資料掲載の手順であり、このレビューでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
