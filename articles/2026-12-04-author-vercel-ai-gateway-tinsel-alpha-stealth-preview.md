---
name: "Vercel AI GatewayでTinsel Alphaをstealth previewとして利用する手順"
genre: "article"
url: "https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "無料提供はstealth期間中とされるが、その期間や利用上限、APIキー取得に必要なアカウント・カード条件は記事で確認できない。記事の手順による実用性や再現性は未確認。"
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/f3rn4ndoluiz/status/2129894524906561789"]
fetched_at: "2026-12-07T11:28:57.756288+00:00"
---

# Vercel AI GatewayでTinsel Alphaをstealth previewとして利用する手順

## テーマ

- Vercel AI Gateway経由でTinsel Alphaを使う手順。

## 著者の主張

- Vercelは、Tinsel Alphaをstealth previewとして提供し、stealth期間中は無料で使えると説明している。コード作業やエージェントの反復的なサブタスク、ツール呼び出し向けの小型モデルで、文書の要約・抽出にも対応すると記載。モデル名は `stealth/tinsel-alpha`。利用方法はAI SDK、OpenAI互換のChat Completions/Responses API、Anthropic互換のMessages API、またはAI Gateway接続済みコーディングエージェント。Vercelの手順では、Claude Code、Codex、Cursorなどで最新のVercel CLIを用意して `npx vercel ai-gateway setup` を実行し、エージェントで `stealth/tinsel-alpha` を選択する。これらの機能・効果は記事中のVercelによる説明。

## 裏取り・注意点

- 記事にはモデルを呼び出す手順と、1Mトークンのコンテキスト、stealth期間中の無料提供が記載されている。別のVercel公式モデルページでもモデル名と1Mコンテキスト、無料表示を確認できる。記事はZero Data Retentionに非対応と明記。無料提供の終了時期や利用上限、アカウント・カード要件は記事から確認できず、実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Vercel公式記事](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)（2026-12-04公開）。モデル情報の照合：[Vercel AI Gatewayモデルページ](https://vercel.com/ai-gateway/models/stealth/tinsel-alpha)。

## 変更履歴

- 2026-12-07: 初回登録
