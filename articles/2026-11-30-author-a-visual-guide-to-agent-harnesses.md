---
name: "A Visual Guide to Agent Harnesses"
genre: "article"
url: "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
published: "2026-11-30"
flags: ["unverified"]
risk_notes: "記事が述べる実装・動作の説明は独立に再現・検証していない。記事記載のスナップショットはTinyAgent v0.1.1、Pi v1.2.0、OpenCode v2.0.29、Hermes 0e427d7、OpenClaw v2026.10.3。現行版での一致や実用性は未確認。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/xiaomovps/status/2129926785496416745"]
fetched_at: "2026-12-08T06:37:25.395451+00:00"
---

# A Visual Guide to Agent Harnesses

## テーマ

- TinyAgentを教育用の基準として、Pi、OpenCode、Hermes、OpenClawの設計を図解で比較する、エージェントハーネスの解説記事。

## 著者の主張

- 著者は、ハーネスがツール実行、セッション保存、メモリ、制約などを担い、同じLLMでも異なるエージェント体験につながると説明する。記事では、Piの会話圧縮・分岐可能なJSONL履歴、OpenCodeの共有サーバー・Plan Mode・サブエージェント、Hermesのセッション後のスキル学習、OpenClawのチャット連携・heartbeat・記憶整理を取り上げる。これらは記事の説明であり、独立実測の結果ではない。

## 裏取り・注意点

- 著者は比較対象のスナップショットをTinyAgent v0.1.1、Pi v1.2.0、OpenCode v2.0.29、Hermes 0e427d7、OpenClaw v2026.10.3と明記している。記載された構成・閾値・動作は記事内の説明として確認した。各プロジェクトの該当バージョンのREADMEやコードとの個別照合、実行再現はしていないため、記事の説明を現行版の仕様や実用上の効果として一般化しないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Maarten Grootendorst, “A Visual Guide to Agent Harnesses,” 2026-11-30. https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses

## 変更履歴

- 2026-12-08: 初回登録
