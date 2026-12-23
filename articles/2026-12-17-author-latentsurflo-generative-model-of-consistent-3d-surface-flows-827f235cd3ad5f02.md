---
name: "LatentSurflo: Generative Model of Consistent 3D Surface Flows"
genre: "article"
url: "https://arxiv.org/abs/2612.29386"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "論文本文によると実装コードは確認時点で公開予定（coming soon）。投稿文の「6ベンチマーク」「従来Surflo比1.2–1.5倍」という説明は、論文要旨および著者ページにある「8ベンチマーク」と一致しないため、論文の比較結果の詳細としては採用しない。実用環境での再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134061145933640038"]
fetched_at: "2026-12-23T03:01:22.569980+00:00"
---

# LatentSurflo: Generative Model of Consistent 3D Surface Flows

## テーマ

- 未姿勢指定の1枚以上の画像から、観測されていない部分も含む一貫した3Dシーンと詳細メッシュを生成する研究論文。

## 著者の主張

- 論文では、画像条件付きのlatent flowで一つのもっともらしいシーン潜在表現を生成し、それを条件にpoint flowで表面上の3D点を任意数サンプリング、最後に画像条件付き生成メッシャーでメッシュ化する構成を説明している。著者らは1〜16視点の8つの屋内・屋外ベンチマークで、全体再構成・シーン補完手法より精度と表面の鮮明さが高く、視点ごとのpointmapモデルより完全性が高いと報告している。これは論文著者の報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで著者、要旨、投稿日を確認。著者本人の研究ページも同論文を紹介し、コードを「coming soon」としている。入力投稿にあるベンチマーク数とSurflo比の数値は論文要旨の記載と整合しないため、ここでは論文要旨の範囲に限定した。実装コードによる再現確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.29386
著者本人の研究ページ: https://anttwo.github.io/

## 変更履歴

- 2026-12-23: 初回登録
