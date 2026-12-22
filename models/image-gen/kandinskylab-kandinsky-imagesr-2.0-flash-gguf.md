---
name: "Kandinsky ImageSR 2.0 Flash GGUF"
genre: "image-gen"
url: "https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-Flash-GGUF"
model: "kandinskylab/Kandinsky-ImageSR-2.0-Flash-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "対象モデルカードの本文は取得できなかった。公式READMEとComfyUIガイドで確認できる範囲を掲載。投稿の0.88秒・9.02倍はFlash＋TAEF1の著者測定値であり、GGUF版固有の速度ではない。TAEF1では質感や色が変化する可能性がある。"
downloads: 507
likes: 6
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134793231904968964"]
fetched_at: "2026-12-21T11:58:06Z"
---

# Kandinsky ImageSR 2.0 Flash GGUF

## 出来ること

- 画像を原寸で補正する×1、2倍・4倍の拡大に対応するFlash 2BのGGUF Q8_0版。公式READMEではプロンプト不要の1ステップ処理と説明されている。Creativityは0〜8で、既定値は4。細かい文字や模様を残したい場合は低い値が推奨されている。

## 目的・背景

- 静止画像の超解像向け。公式ベンチマークではH100 80GB、1024×1024から4096×4096、Creativity 4で従来4Bが7.98秒、Flash 2Bが4.58秒、Flash＋TAEF1が0.88秒。3回のウォーム実行の中央値で、モデル読み込みとPNG書き出しを除く。対象GGUF版の速度としては扱えない。

## 収録ファイル

- 公式ガイドではFlashのBF16モデルを指定し、対応するGGUFファイルをtransformer_weightsに指定する方式を案内している。GGUF版の正確な収録ファイル一覧は取得できなかった。

## 実行条件

- 公式ComfyUIガイドはネイティブBF16対応のCUDA GPUを要求。Flashではattentionをnative、compile_ditをオフにする。高速化にはPyTorchとCUDAに合うNATTENが利用でき、未導入時はPyTorchの近傍Attentionに切り替わる。公式コードとモデルのライセンスはMITと記載され、同梱FLUX.1-schnell VAEはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ガイドに従いComfyUI ManagerでKandinsky ImageSR 2.0を導入して再起動する。Flashの同梱例はRegistry版0.2.1以降。モデルにkandinskylab/Kandinsky-ImageSR-2.0-Flashを指定し、対応するFlash GGUFファイルをtransformer_weightsに設定する。入力画像、倍率、Creativityを選び実行する。

## 変更履歴

- 2026-12-22: 初回登録
