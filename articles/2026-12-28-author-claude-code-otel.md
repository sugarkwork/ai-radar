---
name: "Claude CodeをOTelで観測する：コスト・文脈・失敗の見方と、記録しない設計"
genre: "article"
url: "https://zenn.dev/miyan/articles/claude-code-otel-cost-context-failures"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "記事に記載された実測はClaude Code v2.1.339の隔離した1ターンなどに限られ、実Collector／実バックエンドや複数の新仕様は未検証。記事も最小構成の例を未実測としている。記載内容の実用性・再現性は独立確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137521909436944506"]
fetched_at: "2026-12-28T18:43:29.550735+00:00"
---

# Claude CodeをOTelで観測する：コスト・文脈・失敗の見方と、記録しない設計

## テーマ

- Claude Codeの利用状況をOpenTelemetry（OTel）で自前のバックエンドへ出し、コスト、文脈量、失敗、待ち時間を観測する方法と、記録する内容・識別情報を抑える設計。

## 著者の主張

- 著者は、メトリクスは集計や急増検知、ログ／イベントはプロンプト単位の内訳、betaのトレースはターン内の待ち時間調査に向くと説明する。最小構成として、telemetryを有効化し、OTLPのメトリクスとログのexporter、protocol、endpointを設定してClaude Codeを起動し、公式の指標・イベントで疎通確認する手順を掲載。コストは請求額の確定値ではなく推定値として扱い、1リクエストの入力量はinput_tokensにcache_read_tokensとcache_creation_tokensを加えて見ること、失敗を複数種に分けて単一の合計にしないことを提案している。内容フラグは既定オフとし、識別子や保持期間も配布前に決めるよう勧めている。これらの運用上の推奨は著者の判断で、公式が推奨順として示したものではない。

## 裏取り・注意点

- 記事は公式Claude Code Monitoring、changelog、Agent SDK observability、costs資料を根拠として挙げ、公式仕様・著者の限定的な実測・著者の運用判断を区別している。著者が記す実測範囲はv2.1.339の隔離した1ターンなどで、記事中の最小構成例自体も未実測。新しい属性や一部トレース仕様、実バックエンドでの挙動など未確認事項を明示しており、版上げ時は現行公式資料を再確認するよう記載している。記事の手順・説明自体は掲載対象だが、環境を問わない動作や再現性を独立に確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料（記事本文・公開日）：https://zenn.dev/miyan/articles/claude-code-otel-cost-context-failures
記事が参照する公式資料：https://code.claude.com/docs/en/monitoring-usage 、https://code.claude.com/docs/en/changelog 、https://code.claude.com/docs/en/agent-sdk/observability 、https://code.claude.com/docs/en/costs

## 変更履歴

- 2026-12-28: 初回登録
