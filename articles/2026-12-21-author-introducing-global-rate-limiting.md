---
name: "Introducing global rate limiting"
genre: "article"
url: "https://blog.cloudflare.com/global-rate-limiting/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "Cloudflareの説明では、カウンター同期は非同期で、急激なトラフィック増加時にはグローバル値の反映に遅れ、閾値超過後も追加リクエストが通る場合がある。現在はAdvanced Rate Limiting向けearly accessで、利用開始にはアカウントチームへの連絡が必要。機能の有効性や実用上の再現性は独立検証していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135235404404248831"]
fetched_at: "2026-12-22T08:32:48.128867+00:00"
---

# Introducing global rate limiting

## テーマ

- Cloudflareの複数データセンターで共有するグローバルレート制限。APIキーやセッションIDなど、複数拠点から使われる特性に対するカウンター集計と設定方法を扱う。

## 著者の主張

- 著者らによると、従来のRulesetsのレート制限はデータセンターごとにカウントするため、複数拠点に分散したリクエストが各拠点の閾値未満でも合計でオリジンの想定を超える場合がある。新機能は各拠点のカウンターを階層型の複製基盤で集計し、更新差分を非同期に同期して各拠点が更新済みのグローバル値に対して判定する。記事記載の設定手順は、レート制限ルールの作成・編集時にダッシュボードの「Use global rate limiting」を選ぶか、APIのcharacteristicsからcf.colo.idを除くこと。利用可能なcharacteristicsはip.srcとcf.unique_visitor_idを除くフィールドとされる。

## 裏取り・注意点

- 上記の機能、設定方法、適用条件、非同期同期による遅延の説明はCloudflare公式ブログの記載に基づく。記事では、同期の伝播時間中は急増時に閾値超過後のリクエストが通る可能性があり、全体同期に遅延・障害があればデータセンター単位の制限にフォールバックすると説明している。early accessはAdvanced Rate Limitingの顧客向けで、利用にはアカウントチームへの連絡が必要。投稿文の「純IPルールには使わない」は記事の説明と一致する。ここに記載した仕組み・効果は著者の説明であり、独立した実測結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式ブログ「Introducing global rate limiting」（著者: Andrew Jeffery、Andrei Berlin、Daniele Molteni、2026-12-21）。https://blog.cloudflare.com/global-rate-limiting/

## 変更履歴

- 2026-12-22: 初回登録
