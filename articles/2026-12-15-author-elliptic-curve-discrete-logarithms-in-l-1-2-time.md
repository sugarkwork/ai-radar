---
name: "Elliptic Curve Discrete Logarithms in L[1/2] Time"
genre: "article"
url: "https://hexagonmath.org/2612.02490v1"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "主要部分はAI生成で、人間による確認と理解の両方を満たした部分はないと著者が明記。明示定数√12の証明は端から端まで形式検証されておらず、実用性・再現性は未確認。公開ページは12月15日、PDF表紙は12月16日と記載。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ganfanren_ai/status/2133486969229328392"]
fetched_at: "2026-12-25T06:09:49.091525+00:00"
---

# Elliptic Curve Discrete Logarithms in L[1/2] Time

## テーマ

- 有限体上の一般楕円曲線離散対数問題について、古典計算による決定的な準指数時間アルゴリズムを提案する研究論文。楕円ネット、テータ関数、格子ガウス和を結び付け、重み付き和から離散対数の各桁を復元する構成を説明する。

## 著者の主張

- Kaiyi Zhang は定理1.2で最悪時 L_q[1/2,√12] の単一テープ計算時間上界を主張する。定理1.1は別アルゴリズムについて、ある定数 c>0 に対する L_q[1/2,c] 上界のLean 4形式証明を参照する。Codexが設計、導出、形式化、有限テスト、執筆に大きく寄与したと記載する。

## 裏取り・注意点

- 一次資料で二つの定理の区別と形式検証の範囲を確認した。√12の上界には数学的議論が必要で、補助Lean検証は明示的な仮定の下でテープ局所性と時計計算を検査する。独立した数学的正当性の検証は未実施。論文は実用的な性能の逆転点を予測しないと明記する。投稿にある封号理由や他社の非公開成果の推測は本論文で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者の公開記録と版固定PDF：https://hexagonmath.org/2612.02490v1 および https://hexagonmath.org/pdf/2612.02490v1 。公開記録から補助資料のリリース https://github.com/kzoacn/math/releases/tag/ec-dlog-sqrt12-v1 と形式証明 https://github.com/kzoacn/math/releases/tag/ec-dlog-lean-v1 が参照されている。

## 変更履歴

- 2026-12-25: 初回登録
