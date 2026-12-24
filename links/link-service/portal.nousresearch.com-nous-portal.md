---
name: "Nous Portal"
genre: "link-service"
url: "https://portal.nousresearch.com/"
pricing: "freemium"
pricing_detail: "無料プランは無料モデルのみ。Plus $20/月、Super $100/月、Ultra $200/月。Qwen4 Maxは入力$1.43／出力$4.28 per 1M tokens と公式カタログに掲載。プラン利用枠・従量料金の適用条件は公式ページ参照。"
signup_required: true
flags: ["unverified"]
risk_notes: "公式ページではQwen4 Maxは従量料金のモデルとして表示され、5日間の無料提供は確認できなかった。無料プランは無料モデルのみと記載されており、投稿の無料期間・対象モデル条件は裏付けられない。利用にはNousアカウントでのログインが必要。"
type: "link"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2123166091451249070"]
fetched_at: "2026-12-24T00:00:00Z"
---

# Nous Portal

## 目的

- Nous ResearchのPortalサービス。Hermes Agentからモデルカタログとツール群を利用できる。

## 何ができるか

- 公式ページは数百のモデルへのアクセスと、検索・スクレイピング・画像生成・ブラウザー利用・音声などのTool Gatewayを案内している。Hermes公式手順では `hermes setup --portal` を実行し、OAuthログイン後にモデルを選択してNousを推論プロバイダーに設定し、Tool Gatewayを有効化する。投稿者が述べるQwen4-Maxの100万コンテキスト・原生視覚について、このPortalページでは確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式ページのプラン表はFree（$0、無料モデルのみ）、Plus（$20/月）、Super（$100/月）、Ultra（$200/月）。モデル一覧ではQwen4 Maxが入力$1.43／出力$4.28 per 1M tokens。投稿の「5日間無料」は確認できない。

## 登録の要否

- Portal OAuthでログインするためNousアカウントが必要。公式手順は `hermes setup --portal` がOAuthログインを行うと説明している。

## 変更履歴

- 2026-12-24: 初回登録
