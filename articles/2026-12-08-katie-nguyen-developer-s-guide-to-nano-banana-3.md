---
name: "Developer's guide to Nano Banana 3"
genre: "image-gen"
url: "https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3"
published: "2026-12-08"
author: "Katie Nguyen"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2134979083364921706"]
fetched_at: "2026-12-21T14:03:57.529940+00:00"
---

# Developer's guide to Nano Banana 3

## テーマ

- Google Cloud の開発者向け Nano Banana 3 画像生成・編集ガイド。Interactions API を使う Python の実装例を紹介する。

## 著者の主張

- 著者 Katie Nguyen は、透明背景、動画を参照した画像生成、複数画像の合成、マスク編集、レイヤー分解、編集可能な SVG を紹介している。Google Cloud プロジェクトで Gemini for business の API を有効にし、google-genai を更新してクライアントを初期化する手順を掲載。透明背景は ImageResponseFormat の background="transparent" を指定する。レイヤー分解は背景と透明な前景を分けるようプロンプトで指示する。

## 裏取り・注意点

- 公式モデル文書はレイヤーごとの画像出力課金と Flex 非対応を確認できる。標準料金の画像出力目安は 1K $0.034、2K $0.05、4K $0.113、8K $0.34。SVG の埋め込みラスター層は最大 2K で、4K・8K 指定は合成プレビューのみを拡大する。入力画像は既定の HIGH で 1,120 トークンだが、mediaResolution により変わる。マスクは同寸のロスレス二値 PNG、白が編集・黒が保持。境界付近は調整され得る。直接 8K 拡大には 2K 相当以上の入力が必要。実機での動作、実用性、再現性は未確認。

対応言語: 画像生成で推奨される言語は ar-EG、de-DE、EN、es-MX、fr-FR、hi-IN、id-ID、it-IT、ja-JP、ko-KR、pt-BR、ru-RU、uk-UA、vi-VN、zh-CN。（出典: https://docs.cloud.google.com/gemini/platform/models/capabilities/gemini-image-generation-limitations）
日本語対応: 画像生成の推奨言語に ja-JP を明記。日本語の文字描画精度は未確認。（出典: https://docs.cloud.google.com/gemini/platform/models/capabilities/gemini-image-generation-limitations）

## 出典

- Google Cloud Blog の原記事、Gemini Nano Banana 3 モデル文書、Google Cloud 料金表、画像生成制限文書を確認。

## 変更履歴

- 2026-12-22: 初回登録
