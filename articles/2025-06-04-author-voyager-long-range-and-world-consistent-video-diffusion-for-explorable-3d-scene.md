---
name: "Voyager: Long-Range and World-Consistent Video Diffusion for Explorable 3D Scene Generation"
genre: "article"
url: "https://arxiv.org/abs/2506.04225"
published: "2025-06-04"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133796904567988233"]
fetched_at: "2026-12-24T10:15:17.538690+00:00"
---

# Voyager: Long-Range and World-Consistent Video Diffusion for Explorable 3D Scene Generation

## テーマ

- 単一画像と利用者指定のカメラ経路を入力に、シーンを探索するRGB・深度動画と3D点群シーケンスを生成するVoyagerの技術論文。

## 著者の主張

- 著者らは、RGBと深度を同時生成し、既存のワールド観測を条件にすることでフレーム間の整合性を保つ設計を説明している。初期画像を深度とカメラ情報から3D点群に投影し、各カメラ視点へ投影した部分RGB・深度観測を次の生成条件にする。生成フレームは点群キャッシュへ戻して更新する。長い探索では点群キャッシュから冗長点を間引き、キャッシュを条件とする自己回帰的な動画生成と滑らかなクリップサンプリングでシーンを拡張する。論文では、実写動画とUnreal Engineの合成レンダーを含む10万超の動画クリップを用意するデータエンジンも述べている。これらの性能・効果は著者らによる報告であり、独立した再現や実用環境での検証は未確認。

## 裏取り・注意点

- arXiv掲載の論文本文で方式と著者らの実験報告を確認。本文は方式の手がかりとして読めるが、記載された手順の実用性・再現性は独立確認していない。GitHubの公開READMEには推論手順、カメラ経路の作成、RGB-D出力からPLY点群を出力する例がある。これは関連する公開コード資料であり、本記事の主張を独立実測した証拠ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv、2025-06-04提出）: https://arxiv.org/abs/2506.04225
公式GitHub README（関連する実行・点群出力手順）: https://github.com/Tencent-Hunyuan/HunyuanWorld-Voyager/blob/main/README.md

## 変更履歴

- 2026-12-24: 初回登録
