---
name: "ABot-World-0.5: Reliable Physical Intelligence via Scaling"
genre: "article"
url: "https://arxiv.org/abs/2612.05986"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "投稿の8.26倍はデコーダ単体の比較。Haloの720p・24 FPSには論文の測定環境でB200 GPUが4台必要。性能値は著者報告で独立検証は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2136275241139908645"]
fetched_at: "2026-12-25T05:34:40.448742+00:00"
---

# ABot-World-0.5: Reliable Physical Intelligence via Scaling

## テーマ

- ABot-World-0.5は操作履歴と場面の状態を条件に映像を生成する世界モデル。Iris-5Bの映像生成とHalo-30Bの音声付き映像生成を扱う。

## 著者の主張

- PhysTracerで物理的な因果イベントを収集・注釈し、EventAlignで局所イベントの指示を映像・音声の時間区間に対応付ける。著者の測定ではRTX 5090一枚、1280×704でIrisがLightVAE使用時21.05 FPS、FantasyDecoder使用時16.97 FPSを記録した。

## 裏取り・注意点

- 論文表2の測定にはネットワーク転送や表示を含まない。8.26倍はRTX A6000上の480p・22フレームでのFantasyDecoderとWan2.2 causal decoderの比較。Haloの音声同期24 FPSは480pでB200一枚、720pで四枚と報告されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv初回投稿は2026年12月3日。12月4日改訂版の4.6節、表1・2に性能条件が記載されている。https://arxiv.org/abs/2612.05986 https://arxiv.org/html/2612.05986v2

## 変更履歴

- 2026-12-25: 初回登録
