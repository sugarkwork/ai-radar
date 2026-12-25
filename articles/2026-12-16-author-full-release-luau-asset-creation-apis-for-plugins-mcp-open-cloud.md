---
name: "[Full Release] Luau Asset Creation APIs for Plugins, MCP, Open-Cloud"
genre: "article"
url: "https://devforum.roblox.com/t/full-release-luau-asset-creation-apis-for-plugins-mcp-open-cloud/5035325"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133623267785372070"]
fetched_at: "2026-12-25T02:00:53.099816+00:00"
---

# [Full Release] Luau Asset Creation APIs for Plugins, MCP, Open-Cloud

## テーマ

- Robloxの制作ツール向けLuauアセット作成APIの正式公開。AssetService:CreatePlatformContentAsyncによるモデルなどの公開、既存アセットの更新、内部参照のアップロード、権限管理を扱う。

## 著者の主張

- 公式告知の著者itsFrank17によると、新APIは作成とバージョン更新を統合し、公開バージョンに固定されたContentを返す。モデルが参照する未公開のEditableMeshやEditableImageなども自動アップロードされ、配置済みインスタンス自体は変更されないという。旧APIにも内部参照の自動アップロードが追加されたと説明している。

## 裏取り・注意点

- 公式AssetService文書で、Contentの返却、UpdateTarget、Open Cloudでの更新制限を確認。告知ではローカルプラグインはFile > Studio Settings > AdvancedのAllow Local Plugins To Create Assetsを有効化し、Creator Storeプラグインは個別の許可、Studio MCPはasset:write権限を必要とする。初回許可ダイアログ時の呼び出しはNotAllowed / Promptedで失敗するため、著者は自動再試行ループを避けるよう案内している。RateLimitedではRetryAfterが提供される場合がある。Open Cloud Luauでの更新にはCreateAssetVersionAsyncを使用する。MeshとImageのバージョン更新は告知時点で未対応。実機での動作・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Roblox Developer Forumの正式公開告知（2026-12-16）
https://devforum.roblox.com/t/full-release-luau-asset-creation-apis-for-plugins-mcp-open-cloud/5035325
Roblox Creator HubのAssetService APIリファレンス
https://create.roblox.com/docs/reference/engine/classes/AssetService
Studio MCPのOpen Cloud権限文書
https://create.roblox.com/docs/studio/mcp-open-cloud

## 変更履歴

- 2026-12-25: 初回登録
