---
name: "Nano Banana Editor"
genre: "image-gen"
url: "https://github.com/markfulton/NanoBananaEditor"
repo: "markfulton/NanoBananaEditor"
license: "AGPL-3.0"
stars: 745
language: "TypeScript"
created: "2025-08-31"
updated: "2026-10-07"
forks: 167
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1844
archived: false
flags: ["unverified"]
risk_notes: "README記載のモデルID・機能・クレジット条件は、Googleの現行仕様やサービス上で独立確認していません。対応する自然言語はREADMEに記載がなく不明です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xclayo/status/2131847110299455746"]
fetched_at: "2026-12-27T09:28:26.260645+00:00"
---

# Nano Banana Editor

## 出来ること

- READMEによると、Gemini画像モデルを使い、テキストや参照画像からの生成、文章による画像編集、ブラシと消しゴムを使ったマスク編集、検索情報に基づくプロンプト、生成結果の比較、履歴管理ができます。PNG・JPG・WebPでのダウンロードも記載されています。対応モデル、入力枚数、出力サイズなどはREADME記載のモデル表を参照してください。

## 目的・背景

- Gemini画像モデルでの生成と編集をひとつのエディタにまとめるReact + TypeScriptアプリとしてREADMEに説明されています。生成結果をローカル履歴に保存し、履歴から分岐できると作者は説明しています。

## 依存関係

- README記載のスタックはReact 18、TypeScript、Tailwind、Zustand、TanStack Query、Konva、Radix、Vite、Supabaseです。セルフホストにはSupabaseプロジェクトとGemini APIキーが必要で、Stripeアカウントはクレジット販売を行う場合のみ任意です。

## 実行条件

- READMEではNode 18以上、Supabaseプロジェクト、Google AI StudioのGemini APIキーを前提としています。手順は依存関係のインストール、環境変数設定、Supabaseマイグレーション適用、Edge Functionsのsecret設定とデプロイ、`npm run dev`の順です。利用にはサインアップとメール確認が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、`npm install`を実行して`.env.example`を`.env`へコピーします。
2. SupabaseのURLとanon keyを`.env`に設定します。
3. `supabase/migrations`のマイグレーションを適用します。
4. READMEの手順に従ってGemini API keyなどのsecretを設定し、`nano-image`などのEdge Functionsをデプロイします。
5. `npm run dev`を実行します。
詳細な設定、Stripe、SMTP、トラブルシューティングについてはREADMEが`docs/self-hosting.md`を案内しています。

## 変更履歴

- 2026-12-27: 初回登録
