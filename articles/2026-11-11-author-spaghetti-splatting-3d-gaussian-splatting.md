---
name: "Spaghetti Splatting：3D Gaussian Splattingを曲線表現へ拡張する研究"
genre: "article"
url: "https://radiancefields.com/spaghetti-splatting-swaps-gaussian-points-for-curves"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "髪の再構成の比較値は論文記載のデータセットと評価条件による。論文は実際の髪の撮影を未解決課題としており、細かなテクスチャには多数の短い線分が必要としている。記事はコード公開予定日を2026-11-23としているが、今回確認した論文資料から公開状況は確認できない。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/tokufxug/status/2120700383001710930"]
fetched_at: "2026-12-05T01:15:56.950024+00:00"
---

# Spaghetti Splatting：3D Gaussian Splattingを曲線表現へ拡張する研究

## テーマ

- 3D Gaussian Splatting（3DGS）の点状プリミティブを、カーネルでぼかした線分と、それらを連結したポリラインに拡張する「Spaghetti Splatting」の紹介。細長い形状を連続した曲線として表現し、復元したストランドを物理シミュレーションに利用する研究を扱う。

## 著者の主張

- 記事は、線分ごとに描画してレイに沿って合成することで接続部の重複を避け、線分を分割しても密度を保てば画像が変化しないと説明する。また、ゼロ長の線分は通常の3D Gaussianに相当し、表現が3DGSを包含すると述べる。記事が紹介する髪のストランド精度は2 mm閾値で61.2、比較対象のGaussian Haircutは46.9。これらは論文の評価値であり、記事筆者による独立測定ではない。

## 裏取り・注意点

- 論文ではポリラインを短い線分で近似し、各線分を個別にボリュームレンダリングして接続部での過剰計上を避ける手法を説明している。一般シーン23件などを使った実験と、髪ストランド再構成の比較を報告している一方、実際の髪の撮影は課題として残り、細かなテクスチャの再現には多数の短い線分が必要としている。記事はコード公開予定日を記載するが、今回確認した論文ページだけでは公開の有無を確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日 2026-11-11）: https://radiancefields.com/spaghetti-splatting-swaps-gaussian-points-for-curves
論文（arXiv:2611.12716）: https://arxiv.org/abs/2611.12716

## 変更履歴

- 2026-12-05: 初回登録
