---
name: "LatentSurflo: Generative Model of Consistent 3D Surface Flows"
genre: "article"
url: "https://anttwo.github.io/latentsurflo/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "実装コードはプロジェクトページで「coming soon」とされ、再現・実用性は未確認です。未観測領域の形状は生成された一つの妥当な補完であり、実際の形状を保証しません。性能値は著者らが論文で報告したベンチマーク結果です。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134061145933640038"]
fetched_at: "2026-12-23T03:01:16.941000+00:00"
---

# LatentSurflo: Generative Model of Consistent 3D Surface Flows

## テーマ

- LatentSurfloによる、未姿勢推定の画像から完全な3Dシーンの表面点群とメッシュを生成する研究手法。

## 著者の主張

- 著者らの説明では、入力画像で条件付けたlatent flowが一つの妥当なシーン潜在表現を生成し、point flowがその表面上の任意数の3D点をサンプリングした後、TRELLIS.2を基にした生成メッシャーがメッシュに変換します。テスト時の最適化は行わないとしています。1〜16枚の未姿勢推定画像を入力として記載。著者らは8ベンチマークでの比較結果も報告しています。

## 裏取り・注意点

- プロジェクトページの手法説明とarXiv論文の要旨・提出日は一次資料で確認しました。ページの評価説明では、2〜16視点でF-scoreをシーンサイズの0.1%閾値で比較し、LatentSurfloがSurfloの1.2〜1.5倍と著者らが報告しています。未観測領域は生成による補完で、ページ上でもseedにより異なる例が示されています。コードはcoming soonと記載され、実装の再現性や実利用は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [プロジェクトページ](https://anttwo.github.io/latentsurflo/) · [arXiv論文](https://arxiv.org/abs/2612.29386)

## 変更履歴

- 2026-12-23: 初回登録
