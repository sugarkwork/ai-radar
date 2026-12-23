---
name: "The five components of building a \"company harness\""
genre: "article"
url: "https://www.langchain.com/blog/components-building-company-harness"
published: "2026-10-24"
flags: ["unverified"]
risk_notes: "社内エージェントの利用例や効果は著者らの報告で、独立した実測結果ではない。記事の設計例を他環境で再現できるかは未確認。LangSmith Managed Agentsは公式ドキュメント上Beta。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135684737163469178"]
fetched_at: "2026-12-23T23:34:50.812872+00:00"
---

# The five components of building a "company harness"

## テーマ

- 複数人が利用する社内エージェント基盤（company harness）の設計要素を、LangChain社内のエージェント例を通じて説明する。記事が挙げる要素は、利用者が働く場所への統合、呼び出し元または固定資格情報に基づくID、全体・個人単位の記憶、認証付きサービスへ接続できるサンドボックス実行、スケジュールやイベントによるバックグラウンド実行。

## 著者の主張

- Harrison ChaseとCaspar Broekhuizenは、LangChainのGTM Agent、OpenSWE、Content Studioが共通の設計要素で構築されていると説明する。記事ではSlack上での利用、DMと共有チャンネルでの権限差、サンドボックスとsecret proxy、開発者設定または利用者依頼による定期実行の例を紹介し、Managed Agentsがchannels、crons、sandboxes、memory、identityの基盤を提供すると述べている。これらの社内運用例と評価は著者らの説明。

## 裏取り・注意点

- LangChain公式Managed Agentsドキュメントでも、Deep Agents harness、管理ランタイム、memory・channels・schedules、OAuth接続の説明を確認できる。公式ドキュメントではLangSmith Cloud、BYOC、自社ホスト版v0.18以降でBetaとされる。記事は設計上の考え方と社内事例を示すもので、他環境での再現手順や独立評価を提示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・著者・設計要素・社内事例）: https://www.langchain.com/blog/components-building-company-harness
公式Managed Agentsドキュメント（機能とBeta条件）: https://docs.langchain.com/langsmith/python/managed-agents-overview

## 変更履歴

- 2026-12-23: 初回登録
