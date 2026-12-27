---
name: "BiRefNet"
genre: "other"
url: "https://huggingface.co/ZhengPeng7/BiRefNet"
model: "ZhengPeng7/BiRefNet"
license: "mit"
downloads: 743822
likes: 701
created: "2024-07-12"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "投稿にある「16GBメモリのMac／8GB VRAMのPCで動作」という目安は、モデルカードで確認できず未検証。モデルカードは Transformers と trust_remote_code=True を使う手順を掲載しているため、コードの信頼性や実行環境も利用者側で確認が必要。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:32:26.603607+00:00"
---

# BiRefNet

## 出来ること

- 画像セグメンテーション用のモデル。モデルカードは、二値的な前景・背景の分割（DIS）、顕著物体検出（HRSOD）、カモフラージュ物体検出（COD）向けの重みとして説明している。背景除去やマスク生成に利用できる。

## 目的・背景

- 論文「Bilateral Reference for High-Resolution Dichotomous Image Segmentation」に基づく公式モデル重み。モデルカードには、DIS・HRSOD・CODの3タスクで高い性能を達成したという作者側の説明がある。独立した再測定結果としては扱わない。

## 収録ファイル

- Hugging Faceのモデルリポジトリにモデル重みが公開されている。モデルカードではSafetensors形式と約0.2Bパラメータを表示。

## 実行条件

- モデルカード掲載の例では Python から Transformers の AutoModelForImageSegmentation または image-segmentation pipeline を使用し、trust_remote_code=True を指定する。別の利用例では公式GitHubコードを使う。モデルカードは投稿のMacメモリ／PC VRAM目安を裏付けていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例：`from transformers import AutoModelForImageSegmentation` を読み込み、`AutoModelForImageSegmentation.from_pretrained("ZhengPeng7/BiRefNet", trust_remote_code=True)` でロードする。Transformers利用例では `pipeline("image-segmentation", model="ZhengPeng7/BiRefNet", trust_remote_code=True)` も示されている。

## 変更履歴

- 2026-12-27: 初回登録
