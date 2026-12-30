---
name: "States Before Pixels: Large-scale Text-to-Video Generation in Representation Space（WorldFlow）"
genre: "article"
url: "https://tianxingwu.github.io/pages/WorldFlow/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "評価値や品質・編集効果は著者らの実験および説明に基づくもので、独立検証ではない。記事上の動作例・手順についても、こちらで実機再現はしていない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/OLDPANN/status/2138209973360353408"]
fetched_at: "2026-12-30T18:17:31.994800+00:00"
---

# States Before Pixels: Large-scale Text-to-Video Generation in Representation Space（WorldFlow）

## テーマ

- WorldFlowの論文・プロジェクト解説。テキスト条件から動画の状態表現を生成し、別段階で映像の外観を描画する方式を扱う。

## 著者の主張

- 著者らは、第一段階でV-JEPA 2.1のネイティブ表現からシーン構造と動きを含む状態を生成し、第二段階でVAE潜在空間に色や質感を描画すると説明している。状態を固定して描画用プロンプトを変更すれば、追加学習なしで外観を編集できるとも述べる。深度、光学フロー、セグメンテーション、人物姿勢などへの描画も紹介している。これらは著者らによる説明・実験結果であり、独立した効果確認ではない。

## 裏取り・注意点

- 公式READMEにはLinux、Python 3.11/3.12、BF16対応CUDA GPU等の前提、環境構築、モデル配置、単一・バッチ推論、二段階の微調整、追加モダリティ出力の手順がある。READMEは両段階に英語の詳細キャプションを使うよう記し、Gemmaのモデルページでライセンス承諾と読み取り権限付きHugging Faceトークンが必要としている。README記載のコードライセンスはApache 2.0だが、WorldFlowチェックポイント、LTX由来コード等にはLTX-2 Community Licenseが適用される旨も明記されている。記事ページ自体には公開日表示が見当たらず、著者のarXiv一次資料で2026-12-21の投稿日を確認した。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [プロジェクト記事](https://tianxingwu.github.io/pages/WorldFlow/) · [公式GitHub README](https://github.com/KlingAIResearch/WorldFlow) · [arXiv投稿情報](https://arxiv.org/abs/2612.35523)

## 変更履歴

- 2026-12-30: 初回登録
