---
name: "Vercel AI GatewayのAudited ZDR"
genre: "model-serving"
url: "https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "記事はBasetenとModalを監査完了プロバイダーとして挙げているが、個々の監査レポートの範囲・例外や現在のプロバイダー一覧はこの記事だけでは確認していない。実際の切替動作も独立検証していない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/orangercat/status/2133670037412360546"]
fetched_at: "2026-12-24T23:50:08.620974+00:00"
---

# Vercel AI GatewayのAudited ZDR

## テーマ

- Vercel AI GatewayのAudited ZDR機能と、ZDR条件を考慮した通常ルーティング・フェイルオーバー。

## 著者の主張

- Vercelの告知によると、Standardは独立監査済みプロバイダーに加え、ZDRを提供する一部クラウド事業者とモデル開発者を含む。Strictは公開済みの独立監査があるプロバイダーだけにルーティングとフェイルオーバーを制限する。監査レポートには対象範囲と例外が記載され、利用者が要件適合性を判断できる。記事はBasetenとModalを監査完了の最初のプロバイダーとして挙げ、監査を四半期ごとに繰り返すとしている。

## 裏取り・注意点

- 公式記事で確認できる手がかりは、AI Gateway SettingsのRestrictionsでStandardまたはStrictを選ぶこと、合成リクエストで優先プロバイダー停止時の切替先を確かめること、各プロバイダーの監査レポートで対象範囲と例外を読むこと。投稿の説明は記事のモード説明と整合する。個別レポートの内容や現時点のプロバイダー一覧、実環境での切替結果はこの記事からは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式告知「Audited ZDR is now live on AI Gateway」

## 変更履歴

- 2026-12-25: 初回登録
