---
name: "MiniMax H3-Image 画像生成 API ガイド"
genre: "link-service"
url: "https://platform.minimax.io/docs/guides/image-generation"
pricing: "paid"
pricing_detail: "公式料金ページでは、H3 Imageの最初の5枚は無料、追加分は1枚あたり$0.04と記載。"
signup_required: true
flags: []
type: "link"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ostrisai/status/2120266719461818755"]
fetched_at: "2026-11-30T14:37:39Z"
---

# MiniMax H3-Image 画像生成 API ガイド

## 目的

- MiniMax-H3-Image APIでテキストから画像を生成し、または参照画像をもとに編集する方法を確認するための公式ガイド。

## 何ができるか

- 公式ガイドによると、POST /v1/images/generationsでテキストから生成、POST /v1/images/editsで1〜16枚の参照画像を使った編集ができる。出力は最大20,000,000画素で、縦横サイズまたはアスペクト比と面積レベルを指定可能。Python requestsとOpenAI SDKの例、画像形式・参照画像の制約、ストリーミング設定も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式料金ページの記載では最初の5枚は無料、追加分は1枚あたり$0.04。料金や適用条件は変更される可能性があるため、利用時に公式料金ページを確認する。

## 登録の要否

- API呼び出しにはMiniMax APIキーが必要。キー取得にはプラットフォームアカウントが必要と公式の有料サービス規約に記載されている。

## 変更履歴

- 2026-12-04: 初回登録
