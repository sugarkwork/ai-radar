---
name: "Taalas-Style On-Chip Weights on a $250 FPGA: a Language Model at 60k tok/s"
genre: "article"
url: "https://www.mikeayles.com/blog/on-chip-llm-kv260/"
published: "2026-08-10"
flags: ["unverified"]
risk_notes: "速度・負荷試験・ビット一致などの測定値は記事著者の報告で、ここでは独立に再現・検証していない。集約約59,965 tok/sは16ストリーム・attention window 1の値で、通常の会話品質を示す値ではない。記事によれば、記事内デモはライブ接続ではなく録画。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136693767424123333"]
fetched_at: "2026-12-26T14:43:03.947833+00:00"
---

# Taalas-Style On-Chip Weights on a $250 FPGA: a Language Model at 60k tok/s

## テーマ

- AMD Kria KV260のFPGA fabric内に、約3.16MパラメータのINT4 transformerと関連状態を収める設計例。記事はオンチップメモリに重みを常駐させ、DDRアクセスをトークン生成ループから外す方針を紹介する。

## 著者の主張

- 著者は、重みをURAMに常駐させ、BRAMに活性値やKV cacheを置き、fabric上のシーケンサで推論処理を実行する構成を説明。記事記載の最適化例には、KV cacheによる逐次デコード、C MMIOドライバ、幅広いGEMV datapath、パイプライン化、複数ストリームでの重み共有がある。著者報告では16ストリーム・attention window 1で59,965 tok/s、単一ストリームのfull context構成では19,242 tok/s（cycle計測）、ライブ負荷試験では約21,300 tok/s。これらは条件の異なる値である。

## 裏取り・注意点

- 記事内で著者は、16ストリームの記録構成はattention window 1で会話としては意味が乏しく、単一ストリームのfull context構成とは異なると明記している。また、約1.5 MBの小型モデルはtoy modelであり、記事内デモは録画と説明。数値やビット一致・負荷試験の結果は著者の報告で、独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文に掲載された日付、設計説明、最適化段階、測定条件を参照。Mike Ayles, “Taalas-Style On-Chip Weights on a $250 FPGA: a Language Model at 60k tok/s” (2026-08-10): https://www.mikeayles.com/blog/on-chip-llm-kv260/

## 変更履歴

- 2026-12-26: 初回登録
