---
name: "Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation"
genre: "article"
url: "https://arxiv.org/abs/2612.05610"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "論文に記載された手法・ベンチマーク結果の独立再現や実用環境での動作は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131569738476138837"]
fetched_at: "2026-12-27T14:36:01.820826+00:00"
---

# Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation

## テーマ

- Generate, Track, Match（GTM）は、姿勢や形状が異なる3D形状間の点対応を、複数視点のレンダリング、生成動画内の点追跡、対応候補の統合で求める手法。メッシュと点群を扱う。

## 著者の主張

- 論文では、粗く位置合わせした形状の複数視点画像を動画モデルでつなぎ、投影した始点を動画内で追跡して終点を対象形状へ戻し、複数視点と生成シードの結果を統合すると説明している。対応専用の学習やカテゴリ別テンプレートを必要とせず、Objaverse-Animatchを含むベンチマークで既存手法と比較した結果も報告している。これらは著者による手法説明と評価結果であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで公開日と概要を確認。論文自体に手法の説明があるため、コード配布や別資料での動作証明を登録条件とはしない。生成動画で部位の同一性が崩れると追跡結果も誤り得ることを投稿者が指摘している。プロジェクトページは今回取得できず、実用時の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（著者による一次資料）: https://arxiv.org/abs/2612.05610

## 変更履歴

- 2026-12-27: 初回登録
