---
name: "Programmatic Inference: Compiling Requests into Self-Verifying Programs"
genre: "article"
url: "https://huggingface.co/blog/ibm-research/programmatic-inference"
published: "2026-12-14"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2134896175736291329"]
fetched_at: "2026-12-21T07:14:21.154317+00:00"
---

# Programmatic Inference: Compiling Requests into Self-Verifying Programs

## テーマ

- Programmatic Inference（ProgInf）は、自然言語の要求をモデル呼び出し・検証・再試行を含むプログラムに変換する手法。Granite 4.1 の LoRA をプログラム生成に使い、内部のモデル呼び出しにはアダプターなしのベースモデルを使う。記事は Mellea を利用した生成コードと修復例を掲載している。

## 著者の主張

- 著者の例では、旅行計画に対して角括弧のプレースホルダー、文数上限、禁止語を検査する。初回は15文で失敗し、フィードバック付き再試行で10文となり全検査を通過した。10ベンチマーク平均は3Bで42.8→47.2、8Bで48.4→53.4。修復の比較実験では追加生成トークンが局所修復で約188/175、Best-of-Nで約495/631（3B/8B）と報告されている。

## 裏取り・注意点

- 記事の表2・表3と照合した。全10件の平均改善は投稿記載の値と一致する。修復比較は実行温度0で、追加トークンは遅延の測定値ではない。検証項目には Python の検査とモデル判定があり、生成器が要求を見落とす可能性もある。著者によれば Mellea は公開済みで、ProgInf アダプターとエンドポイント用ツールキットは今後の公開予定。実機での再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [IBM Research 技術記事](https://huggingface.co/blog/ibm-research/programmatic-inference) — 公開日2026-12-14。記事内に実例、評価表、論文とデモへの案内がある。[Mellea](https://github.com/generative-computing/mellea) と [ProgInf デモ](https://huggingface.co/spaces/ibm-granite/prompt2program) は記事が案内する関連先。

## 変更履歴

- 2026-12-22: 初回登録
