---
name: "OpenGame Game UI Database"
genre: "link-inspiration"
url: "https://opengame.io/gui"
pricing: "free"
pricing_detail: "OpenGameは無料で利用でき、画面・クリップは作品で利用可能と説明。ただし画像・クリップ自体の転売や、販売用ストックライブラリ等への再梱包は禁止とREADMEに記載。"
signup_required: false
flags: ["unverified"]
risk_notes: "掲載数や無料・アカウント不要という条件はOpenGameの説明に基づく。独立した動作・件数検証は行っていない。画面とクリップは実ゲームのキャプチャではなく、OpenGameの説明では生成物。"
type: "link"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xRishi/status/2135016470954271008"]
fetched_at: "2026-12-23T00:00:00Z"
---

# OpenGame Game UI Database

## 目的

- ゲームUIを制作する人やコーディングエージェントが、ゲーム画面の参考例を探して制作に活用するためのデータベース。OpenGameの説明では、画面と短い生成クリップをセットで提供する。

## 何ができるか

- OpenGameの公式ガイドによると、MCPサーバーをエージェントに追加し、画面タイプやスタイルなどで検索し、個別画面または一式を取得できる。Codexでは `~/.codex/config.toml` に `[mcp_servers.opengame-gui]` と `url = "https://gui.opengame.io/mcp"` を設定する。接続後は `list_types` でフィルター値を確認し、`search_screens` または `search_sets` で検索、`get_screen` または `get_set` で取得する手順が掲載されている。Claude Code、Cursor、VS Code、Gemini CLI向け設定例もある。これらは公式ガイドに記載された手順であり、ここでは実行確認していない。公式ブログはCLI/API経路も紹介し、画面はNano Banana 2、クリップはVeo 3.1 Fastで作成したオリジナル作品で、実ゲーム映像ではないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式ページとREADMEは無料利用と説明している。READMEでは参考資料、プロンプト、出荷製品などへの利用を認める一方、画像そのものの販売や販売用ライブラリ・素材集・データセットへの再梱包を禁止している。

## 登録の要否

- 公式資料によると、閲覧・検索・MCP/API/CLI利用にアカウントやAPIキーは不要。個人ライブラリの読み取りにはOpenGameトークンが必要とREADMEに記載されている。

## 変更履歴

- 2026-12-23: 初回登録
