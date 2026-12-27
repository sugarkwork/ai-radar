---
name: "Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval"
genre: "article"
url: "https://arxiv.org/abs/2612.17335"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "性能値は論文記載の評価結果であり、独立実測ではありません。投稿本文の「NordicHarbor・1,884枚・79チャンク」のデモ情報は論文ページでは確認できていません。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131418740617076851"]
fetched_at: "2026-12-27T16:33:27.467684+00:00"
---

# Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval

## テーマ

- 長い画像列をチャンク単位で処理し、既存の再構成を参照しながら3D Gaussian Splattingのシーン表現を逐次更新するReMemSplatの手法と評価を解説する論文。

## 著者の主張

- 論文では、既存マップを新しい視点からレンダリングし、再構成済みの領域ではクエリ生成を抑えて、新規または再構成が不十分な領域にGaussianを生成すると説明している。過去チャンクの関連トークンを取得して新しい領域の復元に使い、追加チャンクによって影響を受ける既存トークンも新規トークンとともにrefinerで更新する。著者らのTartanAir V2・512入力ビューの表では、ReMemSplatはPSNR 22.45 dB、2.08M Gaussians、ReCoSplatは14.97 dB、25.69M Gaussiansと報告されている。

## 裏取り・注意点

- 上記の方式と数値はarXiv掲載論文の記述で確認した。論文の評価設定では、TartanAir V2の各環境から768フレームを一様にサンプルし、512ビューを入力、256ビューを評価対象としている。推論時は24画像単位のチャンクを使うと記載されている。ここでの数値は著者らの評価報告で、独立した実機検証ではない。投稿本文にあるNordicHarborのデモ内容は今回確認した論文ページからは裏付けられない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（2026-12-10提出）: https://arxiv.org/abs/2612.17335

## 変更履歴

- 2026-12-27: 初回登録
