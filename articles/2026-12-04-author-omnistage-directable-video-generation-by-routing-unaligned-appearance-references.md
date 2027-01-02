---
name: "OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry"
genre: "article"
url: "https://arxiv.org/abs/2612.06925"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "コードとモデルは公式プロジェクトページで「Coming soon」と記載。論文の方式・実験結果は著者らの報告であり、独立した再現や実用性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129908802505904137"]
fetched_at: "2027-01-02T10:49:07.604510+00:00"
---

# OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry

## テーマ

- OmniStageは、粗い3D人物・物体形状、シーンとカメラの制御に、個別に用意した外観参照を組み合わせる動画生成方式を提案する研究論文。

## 著者の主張

- 著者らの説明では、各前景対象の外観参照と3D制御上の対象をインスタンスIDで対応付け、背景参照はシーン全体の文脈として使う。単一の動画拡散モデルが外観の割り当てと動画合成を共同で行い、参照はデノイズ中も利用可能。利用者は粗い人物・物体モデルを配置・アニメーションし、カメラ軌道と外観参照を指定できる。学習用データは通常動画から幾何制御、対象対応、参照画像、テキストを導出し、参照の拡張で作成時に起こる不一致を模擬すると記載。著者らは各種制御の実験結果を報告しているが、性能評価は論文内の報告であり独立検証ではない。

## 裏取り・注意点

- arXivの論文ページで著者、概要、投稿日を確認。著者らのプロジェクトページにも同じ方式の概要があり、コードとモデルは「Coming soon」と表示されている。投稿で述べられた機能概要は論文・プロジェクトページの記載と整合する。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文（arXiv）](https://arxiv.org/abs/2612.06925) — 方式、学習データ構築、著者らの実験報告、投稿日。
[著者らの公式プロジェクトページ](https://jiayi-wu-leo.github.io/omnistage/) — 方式概要とコード・モデルの公開状況。

## 変更履歴

- 2027-01-02: 初回登録
