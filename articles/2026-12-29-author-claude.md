---
name: "Claudeの不正防止テストとデスクトップアプリ更新に関する告知"
genre: "article"
url: "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "対象範囲、収集情報、テスト停止およびデータ削除に関する説明はAnthropicの自己申告で、独立した検証は確認していない。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/addyosmani/status/2137717905844519226"]
fetched_at: "2026-12-29T04:21:44.629330+00:00"
---

# Claudeの不正防止テストとデスクトップアプリ更新に関する告知

## テーマ

- Claude Desktopで行われた不正防止テストの終了と、テスト用コードを削除するためのアプリ更新についての公式告知。

## 著者の主張

- Anthropicは、テストを2026年12月15日から27日までFree、Pro、Max、Ultraの利用者の10%未満に実施し、Team、Enterprise、APIアカウント、ターミナル版Claude Codeでは実施しなかったと説明している。端末識別子、ハードウェア情報、システム・セキュリティ設定、ネットワーク・地域設定などを収集した一方、チャット、文書、入力内容は読んでいないと述べている。テストは全利用者向けに停止済みで、収集データを削除中としている。非アクティブなコードの除去にはClaude Desktopの最新版への更新が必要で、Linuxでaptを使う場合は「sudo apt update && sudo apt upgrade」と案内。安定版は20.3155.2、latestは20.9373.0以上、staggeredは19.39161.8以上と記載されている。

## 裏取り・注意点

- 上記の実施内容、対象範囲、データ処理、更新版の説明は公式記事に記載されたAnthropicの説明として確認した。独立した端末調査やデータ削除の確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic Claude Help Center「Removing a fraud prevention test from Claude」

## 変更履歴

- 2026-12-29: 初回登録
