---
name: "MiniMax-H3-Tiny-ComfyUI"
genre: "video-gen"
url: "https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-ComfyUI"
model: "H3-Tiny/MiniMax-H3-Tiny-ComfyUI"
license: "other"
downloads: 100229
likes: 46
created: "2026-11-21"
updated: "2026-11-24"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2124671544895078583"]
fetched_at: "2026-12-27T06:34:37Z"
---

# MiniMax-H3-Tiny-ComfyUI

## 出来ること

- MiniMax H3を構造化プルーニングしたモデルのComfyUI用チェックポイント。参照画像からの動画生成（Ref2VA）、先頭・末尾フレーム指定またはテキストからの動画生成（FL2VA/T2VA）に対応するチェックポイントを収録。モデルカードは動画と音声の同時生成を説明しています。

## 目的・背景

- H3-TinyのモデルをComfyUIのネイティブMiniMax H3対応で読み込める単一ファイル形式にした配布物。モデルカードには、bf16とINT8のファイル、および異なるワークフロー・モデルサイズのチェックポイントが記載されています。

## 収録ファイル

- bf16/INT8のsafetensorsチェックポイント。モデルカードに17B Ref2VA、17B FL2VA/T2VA、14B OKD Ref2VA、17B FewStep Ref2VAが記載されています。テキストエンコーダーと動画・音声VAEは別途Comfy-Org/MiniMax-H3から取得する手順です。

## 実行条件

- ComfyUIのMiniMax H3対応が必要です。通常のチェックポイントはモデルカード記載の設定で50ステップ、FewStep版はH3-Tinyカスタムノードを追加して既定6ステップ（4以上）で使用します。配布者はINT8について、1344×768・243フレーム・H200でのVRAM等の結果を報告していますが、これは配布者による記載で独立検証ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- チェックポイントをComfyUI/models/diffusion_models/に置き、指定のテキストエンコーダーをmodels/text_encoders/、動画・音声VAEをmodels/vae/に配置します。ComfyUIのMiniMax H3 Image to VideoまたはReference to Videoワークフローを開いてチェックポイントを選択。通常版は50ステップ、simpleスケジューラー、CFGなしのBasicGuiderを使う手順です。FewStep版は配布元のH3-Tinyノードを導入し、Few-Step LoaderとFew-Step Sigmasを使います。

## 変更履歴

- 2026-12-27: 初回登録
