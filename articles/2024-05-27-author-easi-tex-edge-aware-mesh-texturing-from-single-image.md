---
name: "EASI-Tex: Edge-Aware Mesh Texturing from Single Image"
genre: "3d-motion"
url: "https://sairajk.github.io/easi-tex/"
published: "2024-05-27"
flags: ["unverified"]
risk_notes: "unverified。記事および論文に記載された手法の実用性・再現性は、この確認では独立に検証していない。効果に関する記述は著者の説明・報告として扱う。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136914696729235836"]
fetched_at: "2026-12-26T20:59:36.389129+00:00"
---

# EASI-Tex: Edge-Aware Mesh Texturing from Single Image

## テーマ

- 単一のRGB参照画像を使って、既存の3Dメッシュに外観を転写するメッシュテクスチャリング手法の紹介。

## 著者の主張

- 作者ページによると、事前学習済みStable DiffusionをControlNet経由のメッシュエッジと、IP-Adapter経由の参照画像特徴で条件付けし、テキストプロンプトも入力してテクスチャ付きビューを生成する。参照元と対象メッシュは異なるカテゴリや形状でもよいと説明している。IP-Adapterで画像の細部を十分に捉えられない場合に使う任意工程Image Inversionでは、単一画像を使いStable DiffusionのU-NetとIP-AdapterのProjection Networkの一部を数回fine-tuneすると記載。形状への追従や参照画像の細部保持などの効果は著者による説明・実験報告。

## 裏取り・注意点

- 作者のプロジェクトページで手法の入力、条件付け、任意のImage Inversionの概要を確認。arXiv論文ページでは2024年5月27日の投稿日を確認した。GitHub公式リポジトリREADMEの内容はこの確認で照合していないため、実装手順、依存関係、実行条件、ライセンスはここでは案内しない。手法の動作や再現性は独立に検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者のプロジェクトページ: https://sairajk.github.io/easi-tex/
論文の投稿日: https://arxiv.org/abs/2405.17393

## 変更履歴

- 2026-12-26: 初回登録
