---
name: "Running Muse Glimmer 1.5 (30B) + DFlash-2 at 67 tok/s with 576K Context on Dual RTX 3060 12GB"
genre: "article"
url: "https://udero.io/blog/running-muse-glimmer-15-30b-dflash-2-at-67-toks-with-576k-context-on-dual-rtx-3060-12gb"
published: "2026-12-19"
author: "Kamlesh Gurudasani"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135514734212325497"]
fetched_at: "2026-12-23T07:43:08.175389+00:00"
---

# Running Muse Glimmer 1.5 (30B) + DFlash-2 at 67 tok/s with 576K Context on Dual RTX 3060 12GB

## テーマ

- RTX 3060 12GBを2枚使い、llama.cppでMuse Glimmer 1.5 30BとDFlash-2を動かす設定。記事にはCUDAデバイスの割り当て、KVキャッシュ量子化、コンテキスト長の調整と起動コマンドがある。

## 著者の主張

- 著者はllama.cppのコミット79513e8fbで、UD-Q4_K_XLの本体とQ4_K_Mのドラフターを使用。最終設定ではlayer分割、GPU比率0.58,0.42、ドラフターCUDA1、draft n-max 11、greedy、K/Vともq8_0、コンテキスト589824、ubatch 512を指定した。自身の測定ではdecode 67.15 tok/s、prefill 170.6 tok/s。608KではVRAMの余裕がほぼなく、640KのQ8ではメモリ不足だったと報告している。

## 裏取り・注意点

- 実用・再現性未確認。記事の速度と上限は著者の環境での報告。著者によるとtensor分割でアサーションが発生し、layer分割を採用した。元投稿のIQ4_XSに対し、記事の最終設定はUD-Q4_K_XL。576Kは記事中で589824トークンとして設定されている。モデルの配布物やllama.cppの版による互換性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Udero、Kamlesh Gurudasani、2026-12-19。対象記事のHardware and setup、DFlash-2 performance testing、Pushing the context window、Final llama-server commandを確認。

## 変更履歴

- 2026-12-23: 初回登録
