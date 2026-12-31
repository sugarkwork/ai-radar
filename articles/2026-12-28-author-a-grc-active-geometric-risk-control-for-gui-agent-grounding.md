---
name: "A-GRC: Active Geometric Risk Control for GUI Agent Grounding"
genre: "article"
url: "https://arxiv.org/abs/2612.44889"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "手法と精度値は論文著者の報告。独立した再現・実用確認は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2138364512252350773"]
fetched_at: "2026-12-31T11:52:11.004988+00:00"
---

# A-GRC: Active Geometric Risk Control for GUI Agent Grounding

## テーマ

- GUIエージェントが画面上の操作対象を座標で特定する際、その予測が局所的な視覚情報に基づくかを検査し、追加探索のリスクと視覚トークン予算を制御する A-GRC 手法。

## 著者の主張

- 著者らは、拡大切り抜きで座標の空間的一貫性を調べる MOVE と、予測位置の画像領域を消して依存性を調べる ERASE を組み合わせ、違反度を集約して次の探索や停止を決めると説明。論文の Qwen3.5-9B 実験では ScreenSpot-Pro の精度が Direct の 55.79% に対し A-GRC は 65.34%。これは同論文の表にある著者報告値。

## 裏取り・注意点

- 論文本文に手法の数式・アルゴリズム・実験条件が記載されている。論文は ScreenSpot-Pro と MMBench-GUI L2-Advanced の計3,388件、凍結した Qwen3.5-9B、視覚トークン予算 3×C₀ を条件として記載。上記の精度値は ScreenSpot-Pro の値であり、全環境に一般化する独立実測ではない。実装や実用上の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文本文（v1）。

## 変更履歴

- 2026-12-31: 初回登録
