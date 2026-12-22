---
name: "SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing"
genre: "article"
url: "https://arxiv.org/abs/2612.31107"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "手法および論文中の評価結果は独立検証しておらず、実用時の動作・再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135055592079102067"]
fetched_at: "2026-12-21T17:31:07.188658+00:00"
---

# SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing

## テーマ

- 知識編集で、指定した編集の勾配を選択した疎特徴座標に通し、無関係な出力への影響を抑えることを目指すLoRA手法。

## 著者の主張

- 著者らは、凍結したSAEで編集ごとの特徴寄与を評価し、寄与の累積が閾値ρに達する最小の特徴集合を上下限付きで選択、マスクを編集中固定すると説明している。編集損失の勾配はマスクを通し、保存損失は別のマスクなし逆伝播で計算してからLoRA更新に合算する。論文記載の評価構成ではLlama-2-7b-chat-hfの16番目ブロックのMLP down_projだけにLoRAを適用。著者報告のCounterFact結果は成功率99.6、局所性89.5、KL drift 0.16で、比較対象のvanilla LoRAはそれぞれ99.8、63.7、0.65。これらは論文内の実験結果であり、独立実測ではない。

## 裏取り・注意点

- 論文には編集ごとのスコア算出、特徴マスク選択、二段階の逆伝播、評価項目を含むアルゴリズムが記載されている。勾配ルーティングの保証はフック位置での導関数に関するもので、任意のアダプター配置やモデル全体での無干渉を保証しないと著者らは明記している。独立した実装・再現性および実用上の挙動は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文の要旨、手法（§3）、評価設定（§4）、結果（§5）を参照。https://arxiv.org/abs/2612.31107

## 変更履歴

- 2026-12-22: 初回登録
