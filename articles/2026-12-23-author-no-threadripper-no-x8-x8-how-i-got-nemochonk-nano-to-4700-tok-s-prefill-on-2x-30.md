---
name: "No Threadripper, no x8/x8: how I got NemoChonk Nano to 4700+ tok/s prefill on 2x 3090"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yrtccx/no_threadripper_no_x8x8_how_i_got_nemochonk_nano/"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2136239504696516849"]
fetched_at: "2026-12-25T03:06:41.068419+00:00"
---

# No Threadripper, no x8/x8: how I got NemoChonk Nano to 4700+ tok/s prefill on 2x 3090

## テーマ

- PCIe x16+x4構成の2枚のRTX 3090でNemoChonk NanoをStrataから実行する際の、長コンテキストのprefillと生成速度の改善。著者はRyzen 5 5600X、128 GB DDR4、AM4環境を紹介している。関連PRでインデクサ用バッファ、decode時のtop-k処理、GPU間転送を改善する方法を追える。

## 著者の主張

- 著者はPR #10725を参考に、peer GPU使用時にもインデクサ用バッファを拡大する設定変更を試したと報告。130K～240Kのprefillが1190から2075 tok/sになったという。PR #11136ではdecodeのtop-kを並列化し、draft無効の240Kで74.2から93.3 tok/sと報告。PR #11172ではNCX_PEER_SUM=1でpeer側に重み付き行の加算を移し、65Kまでのprefillが2286から4755 tok/sになったという。コメントにはCUDAデバイス順序、peer-pool、コンテキスト長、UltraとDMTP5を指定した設定例もある。

## 裏取り・注意点

- 記事本文と関連PRで変更内容と比較表を確認。#10725のコメントにはpeer使用時のバッファ設定例とVRAM追加消費が記載されている。#11136はdecodeのtop-k分割、#11172はpeer側加算による転送量削減を説明している。#11172は確認時点でDraft。設定例にはmainに存在しないPR由来の環境変数が含まれると著者が注意している。記事の最初と最後の表は各1回の実行で、temperature 1.0、両側にPR #11111を適用。draft有効時の生成速度は最大17%程度変動すると著者は述べる。Windows動作はコメントで未確認。性能値は著者報告であり、独立した再現性・実用性は未検証（unverified）。モデルカードの通常版要件はStrata 0.2.35以降だが、未マージPRの機能がその版で使えることは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元記事：https://www.reddit.com/r/LocalLLaMA/comments/1yrtccx/no_threadripper_no_x8x8_how_i_got_nemochonk_nano/ ・ バッファ関連：https://github.com/Niko1221/Strata/pull/10725 ・ decode並列化：https://github.com/Niko1221/Strata/pull/11136 ・ peer側加算：https://github.com/Niko1221/Strata/pull/11172 ・ モデルカード：https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata

## 変更履歴

- 2026-12-25: 初回登録
