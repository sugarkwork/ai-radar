---
name: "Bienenelfe 1.1 GGUF"
genre: "other"
url: "https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1-GGUF"
model: "Aleph-Alpha/Bienenelfe-1.1-GGUF"
license: "apache-2.0"
downloads: 36533
likes: 67
created: "2026-11-20"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "投稿にあるQ5_K_Mの8K時VRAM推算（約54.5～56.5 GiB）は公式配布ページで確認できていない。実際の必要メモリは実行環境や設定で変わり、この推算の再現性は未確認。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2137334236101128312"]
fetched_at: "2027-01-02T00:30:16Z"
---

# Bienenelfe 1.1 GGUF

## 出来ること

- Aleph AlphaのBienenelfe 1.1をGGUF形式で量子化したモデルを配布。Q5_K_Mを含む複数の量子化版があり、公式カードはドイツ語・英語に重点を置く推論モデルとして説明している。

## 目的・背景

- 配布元は、VRAMまたは統合メモリに合わせて量子化版を選び、量子化ごとの品質差を参照するよう案内している。配布元の評価表ではQ5_K_MのOverall差は基準モデル比+0.1。

## 収録ファイル

- 公式ファイル一覧にBienenelfe-1.1-Q5_K_M.gguf（53.4 GB）を掲載。ほかにIQ1_M、IQ2系、IQ4_XS、Q3_K_M、Q4系、Q6_K、Q8_0などがある。量子化ファイルと設定ファイルにはApache 2.0が適用されるが、配布物に含まれない関連資産等には同ライセンスが及ばない旨を配布元が明記している。

## 実行条件

- 公式配布ページはllama.cppでの利用例を掲載し、同ページの記載ではBienenelfe 1.1対応が取り込まれるまではPR #32891に基づくビルドが必要としている。また、CPUのみでの実行は推奨していない。投稿の8K VRAM推算は配布元の記載ではない。

対応言語: 公式モデルカードで確認できる対応言語はドイツ語と英語。（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例は `llama-server --temp 1.0 --top-p 0.99 --top-k 128 -hf Aleph-Alpha/Bienenelfe-1.1-GGUF:Q4_K_M`。Q5_K_Mを使う場合はモデル指定を `Aleph-Alpha/Bienenelfe-1.1-GGUF:Q5_K_M` にする。対応ビルド条件は実行前に公式カードで確認する。

## 変更履歴

- 2027-01-02: 初回登録
