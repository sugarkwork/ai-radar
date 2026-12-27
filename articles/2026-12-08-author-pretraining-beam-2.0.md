---
name: "Pretraining Beam 2.0"
genre: "article"
url: "https://reflection.ai/blog/pretraining-beam2"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "数値・性能向上・因果関係の評価はReflectionによる報告で、独立検証ではない。記事は評価上の限界として、検証データの表現選択で絶対値や順位が変化すること、異なるラボ間のperplexity対応付けは近似であることを説明している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131965843374235913"]
fetched_at: "2026-12-27T06:45:09.164276+00:00"
---

# Pretraining Beam 2.0

## テーマ

- Beam 2.0の事前学習と、基盤モデルのperplexity評価を比較・予測に使う際の方法上の課題。

## 著者の主張

- ReflectionはBeam 2.0を839Bパラメータ（39B active）、30.7T tokensで事前学習したと報告。記事では、held-out perplexity評価のデータ汚染、文書の表現形式、データ選定がモデル間の順位やscaling-lawによる予測に影響すると説明し、評価条件の統一と独立した評価標準を提案している。

## 裏取り・注意点

- 評価セットの構成、比較結果、学習効率や学習基盤の数値は著者による報告。記事自身が、OpenAIの内部コードベース尺度への変換は近似であり正確なスコアは異なり得ること、表現形式によって順位が変わる場合があることを記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reflection公式記事「Pretraining Beam 2.0」。

## 変更履歴

- 2026-12-27: 初回登録
