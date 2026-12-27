---
name: "MiniMax H3の参照画像を「物ごと」から「場ごと」にまとめ、空間の役割を文章で指定した制作記録"
genre: "video-gen"
url: "https://make-profit.net/2026/11/23/genai-lab-121-minimax-h3-after-bath-sofa-5s-phone-and-vegetable-juice-seven-references-stopped-after-memory-warning-merged-living-room-reference-5-refs-00148-curtain-behind-sofa-00149-wall-behind-curt/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "unverified。参照7枚でメモリ警告、5枚で警告なし、統合画像と役割指定で空間関係が改善したという記述は著者の今回の制作報告であり、独立した再現確認や一般的な効果の裏付けはない。記事自身もモデル一般の性質とは断定していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2124750229694185492"]
fetched_at: "2026-12-27T08:42:16.119069+00:00"
---

# MiniMax H3の参照画像を「物ごと」から「場ごと」にまとめ、空間の役割を文章で指定した制作記録

## テーマ

- MiniMax H3で5秒の室内動画を制作した記録。家具を個別に参照させる方法から、家具の配置を描いたリビング背景1枚を含む参照セットに変え、空間の要素を役割と向きで文章指定した。

## 著者の主張

- 著者によると、参照画像7枚ではテキストエンコーダのメモリ警告が出たため、リビングの参照を1枚にまとめて5枚にした。旧生成ではソファー背面までカーテンになったが、壁を背後、カーテンを左の窓と明記した次の生成を採用。記事では、この条件で「場ごと」の参照と役割・向きの指定が有効だったと報告している。

## 裏取り・注意点

- MiniMax公式API資料は、H3がテキストと参照画像を使うreference-to-videoに対応し、参照画像は最大9枚、参照ファイル全体は最大12件としている。またAPI利用にはPay-as-you-go APIが必要と記載されている。公式資料は記事のメモリ警告や、背景画像の統合・役割指定による改善を検証していない。枚数と結果は著者の個別制作報告で、一般的な効果としては未検証。記事記載では採用動画は5.167秒、672×928・24fps、全体編集は27カット・193.25秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（2026-11-23公開）: https://make-profit.net/2026/11/23/genai-lab-121-minimax-h3-after-bath-sofa-5s-phone-and-vegetable-juice-seven-references-stopped-after-memory-warning-merged-living-room-reference-5-refs-00148-curtain-behind-sofa-00149-wall-behind-curt/
MiniMax公式API資料: https://platform.minimax.io/docs/api-reference/video-generation-v2-create

## 変更履歴

- 2026-12-27: 初回登録
