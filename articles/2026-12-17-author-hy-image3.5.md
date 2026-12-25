---
name: "Hy Image3.5 正式版发布"
genre: "image-gen"
url: "https://hy.tencent.com/research/hy-image35"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "正式版APIは単輪編集。複数ターンの履歴入力はpreview版の仕様で、画質が劣化しないという投稿の保証は確認できない。深度図・法線図は記事中の素材分解用途であり、専用の出力パラメータはAPI文書で確認できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TencentAI_News/status/2133389217845616959"]
fetched_at: "2026-12-25T07:49:08.902342+00:00"
---

# Hy Image3.5 正式版发布

## テーマ

- Tencent混元の画像生成・編集モデルHy Image3.5正式版。透明Alpha画像、系列画像の生成、画像上の視覚指示を使った編集を紹介し、ゲーム・映像制作向けの素材分解とエージェント連携の作例を示す。

## 著者の主張

- Tencentは、透明背景素材や統一感のある組図を生成でき、画像上の指定を使った局所編集が可能と説明する。深度図・法線図・マスク・透明画像への分解を、エージェントで対話的なページへ組み立てる用途も紹介している。品質や一貫性の向上は作者側の説明・内部評価による。

## 裏取り・注意点

- 公式API文書では正式版のモデルIDはhy-image-v3.5。最大2K、単一userメッセージの先頭5参照画像、組図・透明画像・局所編集をサポートする。正式版は単輪同期呼び出しで、履歴を渡す多輪編集はhy-image-v3.5-previewに記載される。TokenHub国際料金表では標準2Kが参考0.032 USD/枚、透明2Kは参考0.048 USD/枚。トークン従量課金であり固定単価ではない。APIにはTencent Cloudアカウント、TokenHub有効化、APIキー、対象モデルの後払い有効化が必要。素材分解例を専用の深度・法線APIとしては扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tencent混元公式発表 https://hy.tencent.com/research/hy-image35
TokenHub公式APIガイド https://indonesia.tencentcloud.com/document/product/1300/83708
TokenHub公式料金表 https://indonesia.tencentcloud.com/document/product/1300/78937

## 変更履歴

- 2026-12-25: 初回登録
