---
name: "NemoChonk-Nano-95B-Warp-EXL3-2.52bpw"
genre: "model-serving"
url: "https://huggingface.co/cglab-org/NemoChonk-Nano-95B-Warp-EXL3-2.52bpw"
model: "cglab-org/NemoChonk-Nano-95B-Warp-EXL3-2.52bpw"
license: "other"
downloads: 96
likes: 0
created: "2026-12-22"
updated: "2026-12-23"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2136228934588994000"]
fetched_at: "2026-12-25T02:49:38Z"
---

# NemoChonk-Nano-95B-Warp-EXL3-2.52bpw

## 出来ること

- NemoChonk-Nano-95Bのテキスト生成用EXL3量子化版。モデルカードによると、512のルーティング対象エキスパートを保持し、約2.52 bpw、31.0 GiBに圧縮。コード生成、推論、ツール呼び出しを重視した較正を実施。提供者の評価では元のMXFP4版に対し、TEB Hardmodeは91→92、IFEVALは92.4%→96.0%、MMLU-Proは82%→78%、LCB-150は72%→62%。加重平均は86.1→83.5。評価は提供者によるもので、独立測定ではない。

## 目的・背景

- 公式MXFP4チェックポイントの59.0 GiBに対し、単一48 GB GPUまたは64 GB統合メモリ機を想定した省メモリ版。コード・技術データを含む較正セットを使い、感度に応じて層とエキスパートにビット幅を配分したと作者は説明する。品質への影響は評価項目によって異なる。

## 収録ファイル

- EXL3混合ビットのSafetensorsチェックポイント。モデルカードには量子化設定と評価表、起動例を収録。lm_headは6 bpw、端のattention・dense層は5 bpw、先頭・末尾各4 MoE層は3.5 bpw、その他のエキスパートは感度に応じ3.0／2.5／2.0 bpw。vision encoderとMTPは省略されている。

## 実行条件

- 作者推奨はWarpGridのCUDA／ROCm／Metal。ExLlamaV3 1.7.5以上およびそのバックエンドを使うTabbyAPIの例もある。カードではllama.cpp、vLLM、SGLangはこのEXL3形式をネイティブ対応しないと説明。ライセンスはMistral 5 Ecosystem Open Weight License。CG/labによれば、サービスとしてのホスティング、または任意の12か月間の売上が10億米ドルを超える企業グループでの利用にはMistralとの別契約が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのhuggingface-cli downloadでチェックポイントを取得し、WarpGridの--modelに保存先を指定する。カードの起動例は--port 8000 --max-slots 4 --max-seq-len 65536 --max-chunk 2048 --default-temp 1.0 --default-top-p 1.0 --default-min-p 0.005。起動後は/v1/chat/completionsにmessagesを送る。外部公開が不要なら待受を127.0.0.1に制限する。

## 変更履歴

- 2026-12-25: 初回登録
