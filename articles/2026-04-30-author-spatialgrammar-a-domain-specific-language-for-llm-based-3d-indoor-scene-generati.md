---
name: "SpatialGrammar: A Domain-Specific Language for LLM-Based 3D Indoor Scene Generation"
genre: "3d-motion"
url: "https://xgrids-3d.github.io/SpatialGrammar/"
published: "2026-04-30"
flags: ["unverified"]
risk_notes: "ページではコード公開が「Coming Soon」とされており、記載された手順や機能の実用性・再現性は未確認。ベンチマーク上の性能向上や通常2〜3回での修正完了は著者らの報告であり、独立実測ではない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138001860195725691"]
fetched_at: "2026-12-30T20:23:55.847572+00:00"
---

# SpatialGrammar: A Domain-Specific Language for LLM-Based 3D Indoor Scene Generation

## テーマ

- 自然言語から室内3Dシーンを生成するためのSpatialGrammar DSL、決定的コンパイル、衝突フィードバックによる反復修正システムSG-Agent、および合成データで訓練したSG-Miniを紹介する研究プロジェクトページ。

## 著者の主張

- 著者らによると、SpatialGrammarは重力に沿ったBEVグリッド上で物体の配置と水平回転を表し、コンパイラが3Dポーズを復元する。壁付けや卓上の物体には階層的なサブレイアウトを使う。SG-AgentはコンパイラとDraft Engineから得る衝突情報・描画結果を用いてDSLを修正する。著者らは、ベンチマークでSG-Agentが既存手法より空間忠実度と物理的妥当性を改善し、104MパラメータのSG-Miniが同条件のより大きなLLMベースラインと同等以上だったと報告している。

## 裏取り・注意点

- プロジェクトページの技術説明を確認。コード欄は「Coming Soon」で、実装・実行手順の再現性は確認できない。性能および通常2〜3反復という記述は著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らのプロジェクトページ: https://xgrids-3d.github.io/SpatialGrammar/

## 変更履歴

- 2026-12-30: 初回登録
