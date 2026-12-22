---
name: "360°-JEPA ViT-L/16 エンコーダ重み"
genre: "other"
url: "https://huggingface.co/Sofilyzia/360-JEPA"
model: "Sofilyzia/360-JEPA"
license: "DINOv3 Licenseの対象。MTPano-140k初期化版はMTPano-140kのApache 2.0条件も適用。重みの配布ページに個別のライセンス表記は確認できず。"
downloads: 0
likes: 52
created: "2026-12-18"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "配布ページは重みがDINOv3 Licenseの対象と説明している。MTPano初期化版にはMTPano-140kのApache 2.0条件も適用される。重みを利用する前に各ライセンス条件を確認すること。Hugging Faceページではダウンロード数を追跡していないため、API由来のdownloads=0は実ダウンロード数を示さない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2134157949673329131"]
fetched_at: "2026-12-22T12:18:44Z"
---

# 360°-JEPA ViT-L/16 エンコーダ重み

## 出来ること

- 360°パノラマ向けに適応したViT-L/16エンコーダ重みを提供する。公式READMEの説明では、画像特徴抽出や下流タスクの固定エンコーダ評価に使用できる。README掲載の著者側評価では、DINOv3-L初期化モデルの回転セグメンテーションや深度指標が改善している。これは掲載された評価値であり、ここで独立に再測定した結果ではない。

## 目的・背景

- カメラの向きが変わっても同じ物理方向に対応する表現を予測する、パノラマ表現学習手法。公式READMEは、回転した256×512の入力をstudent、384×768の正立画像をmomentum teacherに与え、カメラ回転から光線方向を対応付けると説明している。READMEによればteacherとpredictorは推論時に使わない。

## 収録ファイル

- ページにはDINOv3-L初期化の360-JEPA-Pと360-JEPA-C、およびMTPano-140k初期化の360-JEPA-Cの3種類が記載されている。各ファイルは85kパノラマを1 passした後のViT-L/16 student encoderと説明され、対応する推論設定はそれぞれconfigs/dino_p.yamlまたはconfigs/dino_c.yaml。ファイルはweights/に置く手順。

## 実行条件

- 公式READMEの参照環境はLinux、Python 3.10、PyTorch 2.7.1、CUDA 12.8。適応学習と評価はCUDAおよびBF16を使用し、幾何チェックはCPUで実行すると記載。推論ではチェックポイントを指定すれば別途backboneをダウンロードする必要はないとの説明。利用時はDINOv3 Licenseを確認し、MTPano初期化版ではMTPano-140kの条件も確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、チェックポイントをweights/に置き、リポジトリルートから `python extract.py --config configs/dino_c.yaml --checkpoint weights/360-jepa-c-dinov3-l.pth --image data/example.jpg --output outputs/adapted.pt` を実行して特徴を抽出する。READMEは出力をfloat32の `[16, 32, 1024]` テンソルと説明している。学習・評価にはデータ準備、CUDA環境、追加依存物や各データセットが必要。

## 変更履歴

- 2026-12-22: 初回登録
