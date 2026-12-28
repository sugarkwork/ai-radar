---
name: "Monid Free TikTok API"
genre: "link-service"
url: "https://monid.ai/lp/free-tiktok-api"
pricing: "freemium"
pricing_detail: "TikTokの6エンドポイントはLP上で各回$0.00。無料枠は1時間50回・1日200回で無料ソーシャルAPI間共有、UTC 00:00リセット。LP記載では枠超過後に有料エンドポイント利用可能。Jevの動画スコア付けは別料金で入力100万トークンあたり$0.042とLPに記載。"
signup_required: "TikTok開発者アカウントやTikTok APIキーは不要。Monid利用にはMonidアカウント／キーまたはMCP OAuth接続が必要と関連公式資料に記載。"
flags: ["unverified"]
risk_notes: "LPは有料エンドポイントが枠超過後に利用可能と記載する一方、公式TikTok APIページは無料枠超過時にRATE_LIMITEDで拒否と記載しており、超過時の挙動は資料間で一致しない。自動課金・有料切替の条件は確定できない。LPの「No API key」とはTikTok専用キー不要の意味で、SKILL.mdではMonidアカウント・ウォレットを前提とし、MCP接続はブラウザーでOAuth認証すると説明。"
type: "link"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/masahirochaen/status/2130937852095840533"]
fetched_at: "2026-12-28T00:00:00Z"
---

# Monid Free TikTok API

## 目的

- Monid経由で公開TikTokデータをエージェントやコードから取得するサービスの案内。

## 何ができるか

- 公式LPは、キーワード検索（投稿期間・並び順指定）、プロフィール取得、アカウントの最新動画取得、動画詳細、コメント取得、タイムスタンプ付き文字起こしを掲載。利用例として、エージェントに https://monid.ai/SKILL.md を設定手順として読ませる方法を示す。LP記載の機能・数値は提供元の説明で、独立した動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- LPでは上記TikTok各エンドポイントを$0.00/回、無料枠を1時間50回・1日200回（無料ソーシャルAPI間共有）と説明。Jevによる動画スコア付けは別料金で、LPに入力100万トークンあたり$0.042と表示。無料枠超過時の挙動は関連公式資料間で不一致があるため、条件は要確認。

## 登録の要否

- TikTok開発者アカウントやTikTok APIキーは不要との公式説明。Monidを使うためのアカウント／キーまたはMCPのOAuth認証は必要と関連公式資料に記載。

## 変更履歴

- 2026-12-28: 初回登録
