---
name: "ComfyUI-GGUF-Next"
genre: "other"
url: "https://github.com/Zrn59/ComfyUI-GGUF-Next"
repo: "Zrn59/ComfyUI-GGUF-Next"
license: "Apache-2.0"
stars: 18
language: "Python"
created: "2026-11-24"
updated: "2026-12-23"
forks: 6
open_issues: 0
commits_30d: 62
commit_cadence: "daily"
commits_90d: 67
size_kb: 11774
archived: false
flags: ["unverified"]
risk_notes: "READMEでは新機能・高速化の一部をmain（nightly）限定と明記している。掲載時は0.2のリリース版とmainの記述を区別する。性能値はREADME記載の作者測定であり、独立検証済みではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2125179789275435057"]
fetched_at: "2026-12-28T01:10:15.711555+00:00"
---

# ComfyUI-GGUF-Next

## 出来ること

- ComfyUIでGGUFモデルを読み込むノード群を提供する。READMEによると、35種のggmlストレージ形式（うち26種は量子化形式）をPyTorchで処理し、LoRA、モデル保存・マージ、テキストエンコーダー、VRAMが足りない場合の処理などに対応する。README記載の速度・メモリ比較は作者による測定値。

## 目的・背景

- city96/ComfyUI-GGUFのフォークとして、対応する量子化形式や拡散モデル、テキストエンコーダーを増やすことを掲げている。READMEは既存ワークフローとの互換性について、ノードID・入力・カテゴリが同じと説明している。

## 依存関係

- README本文で確認できる範囲では、ComfyUIとPyTorchを利用する。詳細な依存関係は添付README本文から確認できない。

## 実行条件

- READMEにはComfyUI 0.46.4での測定例がある。NVIDIA RTX 20xx以降、AVX-512 VNNIまたはAMX対応CPU、ROCm対応のAMD RX 7000/9000、MacのMetalなど、ハードウェア別の説明がある。機能や速度はデバイス、PyTorch版、nightlyかリリース版かによって異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerから導入する場合、READMEによると既定では0.2.1がインストールされ、nightlyを選ぶとmainの機能を利用できる。GGUF Backend Optionsで処理方式を設定できる。0.1.3由来の画像再現にはGGUF Legacy Processingノードを使う。

## 変更履歴

- 2026-12-28: 初回登録
