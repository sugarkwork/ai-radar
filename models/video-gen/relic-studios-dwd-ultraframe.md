---
name: "DWD UltraFrame"
genre: "video-gen"
url: "https://huggingface.co/Relic-Studios/DWD-UltraFrame"
license: "agpl-3.0"
flags: ["unverified"]
risk_notes: "速度・画質・VRAMに関する数値と比較結果は配布者のモデルカードに記載されたもので、独立した再現確認はしていない。"
model: "Relic-Studios/DWD-UltraFrame"
downloads: 0
likes: 99
created: "2026-12-06"
updated: "2026-12-08"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131513038100631748"]
fetched_at: "2026-12-27T15:01:42Z"
---

# DWD UltraFrame

## 出来ること

- 作者の説明では、MiniMax H3 Ref2VA向けにDiTの隠れ状態から映像を直接デコードするDecoder-Free Diffusionアダプター。T2V、I2V、F2L、複数画像参照のR2Vに対応し、音声付き映像の生成に使う。ComfyUIノードとワークフローを併用し、2+1（3ステップ）または3+1（4ステップ）の生成設定を選べる。

## 目的・背景

- 作者は、通常の5B Video VAEによるデコードの計算負荷を避け、MiniMax H3 Ref2VAの参照画像条件付けを利用した短いステップ数での生成を目的としていると説明。作者自身の比較ではDWDデコードに明るさ上昇と鮮鋭度低下が残るため、下書き生成後に通常のVAEデコードへ切り替える方法も案内している。

## 収録ファイル

- モデルカード記載の主ファイルは `DWD_Ultraframe.safetensors`（2.55 GiB）。作者のComfyUIノード配布にはT2V、R2V、I2V、F2Lなどのワークフローがある。

## 実行条件

- 作者の手順ではComfyUI v0.46以降と `Relic-Studios/ComfyUI-DWD-UltraFrame` ノードを使用。基盤モデルとしてMiniMax H3 Ref2VAのINT8 ConvRot版またはBF16版が案内されている。作者はRTX 3090 24GB向けプリセットも掲載しているが、必要VRAMや速度は設定・モデル構成により異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の手順：ComfyUI RegistryまたはManagerで `comfyui-dwd-ultraframe` を導入して再起動し、配布ワークフローJSONをComfyUIに読み込む。Missing Modelsダイアログから必要モデルを取得し、`DWDUltraFrameConfig` で2+1または3+1と解像度プリセットを選んで実行する。品質を優先する最終出力では、作者の案内に従って通常の `VAEDecode` とMiniMax H3 video VAEへ切り替える方法がある。

## 変更履歴

- 2026-12-27: 初回登録
