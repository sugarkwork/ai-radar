---
name: "Gemini Decision 2: A frontier decision model"
genre: "article"
url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "Decision Index 79、レイテンシー120–170 ms、実用上の改善例はGoogleが記事内で述べた評価・主張で、独立した実測として確認したものではない。投稿にある旧版の信頼度閾値の再調整については、確認した公式記事に記載がない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133190888306479284"]
fetched_at: "2026-12-25T20:00:47.672227+00:00"
---

# Gemini Decision 2: A frontier decision model

## テーマ

- Googleの決定モデル Gemini Decision 2 と Gemini Decisions API の紹介。テキスト、画像、音声、動画、PDFを入力し、固定した質問への確率スコアを返す仕組み、用途、料金、APIの利用例を説明する。

## 著者の主張

- 記事は、モデルが複数のyes/no・選択式・ルーブリック評価を一度のリクエストで処理でき、最大256Kトークンの入力に対応すると説明している。GoogleはDecision Index 79、APIレイテンシー120–170 ms、入力100万トークンあたり$0.10、出力トークン$0と記載し、Google AI Studioに試作用の無料枠があるとしている。これらの性能・料金・効果は記事に記載されたGoogleの説明。

## 裏取り・注意点

- 公式記事にPythonで動画を入力し、noul（yes/no）、choice（複数選択）、score（ルーブリック評価）を同時に指定する例が掲載されている。記事はPython、JavaScript、RESTのガイドと移行ガイドへの案内も掲載。記事中の性能評価や導入事例はGoogleによる報告で、独立検証ではない。投稿が述べる旧版の信頼度閾値の再調整は、この記事では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google公式記事「Gemini Decision 2: A frontier decision model」。公開日: 2026-12-15。https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/

## 変更履歴

- 2026-12-25: 初回登録
