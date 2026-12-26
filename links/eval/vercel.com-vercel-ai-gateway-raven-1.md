---
name: "Vercel AI Gatewayでraven-1を期間限定無料提供"
genre: "eval"
url: "https://vercel.com/changelog/raven-1-now-available-on-ai-gateway-for-free"
pricing: "free"
pricing_detail: "公式告知ではraven-1は2026年12月31日まで無料。AI Gateway APIキーまたはOIDCトークンが必要。判定フォールバックに別モデルを使う場合、そのモデルの利用料が発生する。"
signup_required: true
flags: []
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/yttySs/status/2136289567598862755"]
fetched_at: "2026-12-26T00:00:00Z"
---

# Vercel AI Gatewayでraven-1を期間限定無料提供

## 目的

- AIエージェントの実行軌跡を評価し、タスク完了、ループ、ツール失敗からの回復などを判定する。

## 何ができるか

- 構造化JSON形式のエージェント軌跡を入力し、はい／いいえ、選択式、スコア形式の質問に対して構造化回答と確率を返す。1リクエストで最大10問、コンテキスト長は500万トークンと公式告知に記載。平文状態の入力には対応しない。AI SDK、OpenAI互換Decisions API、TypeSafe互換APIから呼び出せる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式告知では2026年12月31日まで無料。フォールバック先モデルの利用料は別途そのモデルの料金に従う。

## 登録の要否

- 利用にはAI Gateway APIキーまたはOIDCトークンが必要。APIキー取得にはVercelアカウントが必要と公式ドキュメントに記載。

## 変更履歴

- 2026-12-26: 初回登録
