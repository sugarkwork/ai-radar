---
name: "RubyMineからClaude Codeが快適に使えるようになっていた — ACPという仕組みのおかげ"
genre: "article"
url: "https://zenn.dev/masaki_murano/articles/c18a4e366abe80"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "ACPの相互運用性や各エージェントの機能範囲は、記事中でも実装・アダプターに依存する。本文の個人体験や快適さの評価は著者の報告であり、独立した動作・効果測定ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135754822599246135"]
fetched_at: "2026-12-24T04:16:19.790319+00:00"
---

# RubyMineからClaude Codeが快適に使えるようになっていた — ACPという仕組みのおかげ

## テーマ

- RubyMine 2026.3でJetBrains AirからClaude Codeなどのコーディングエージェントを利用する仕組みと、その接続規格Agent Client Protocol（ACP）を解説する。

## 著者の主張

- 著者はRubyMine 2026.3でAgent Sessionsを開くと、インストール済みClaude Codeが既存のCLAUDE.mdやMCP設定を使って動作したと報告している。記事ではAirによるローカルエージェント検出、ACPの通信概要、主要エージェントとIDEの対応状況、Claude CodeやCodexのアダプター利用を説明している。

## 裏取り・注意点

- JetBrainsのRubyMine公式ヘルプは、Airプラグインが既定で同梱・有効であること、既存エージェントの検出、既存の認証利用、ACP互換エージェントとの接続を説明している。公式資料はAgent Sessionsの利用手順も案内する。これらは記事の技術説明を裏付けるが、著者の個別環境での体験や全機能の互換性を独立に検証したものではない。ACPでの連携範囲はエージェントとアダプターの実装に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および記事中で参照されるRubyMine公式ヘルプ、JetBrainsのACP・Air資料。

## 変更履歴

- 2026-12-24: 初回登録
