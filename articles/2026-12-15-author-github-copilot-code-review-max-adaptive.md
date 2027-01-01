---
name: "GitHub Copilot code review: Max・Adaptive・セキュリティスキャンと期間限定割引"
genre: "article"
url: "https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "投稿の「1月14日からAdaptiveが既定」という説明は、確認したGitHub公式ドキュメントと一致しない。ドキュメント上の組み込み既定値はBalanced。割引は2026年12月31日（太平洋時間）までで、確認日時点では終了している。料金は推定値で、PRの規模等により変動し、GitHub Actions分は別。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TiagerBao/status/2138889037943312786"]
fetched_at: "2027-01-01T10:11:07.193475+00:00"
---

# GitHub Copilot code review: Max・Adaptive・セキュリティスキャンと期間限定割引

## テーマ

- GitHub Copilotのプルリクエストコードレビューに追加されたAdaptive/Max、セキュリティ関連スキャン、および自動Adaptiveレビューの期間限定割引。

## 著者の主張

- GitHub公式Changelogは、MaxとAdaptiveおよび各種スキャンの一般提供開始と、自動Adaptiveレビューを対象とする30%割引を告知している。割引期間は2026年12月31日まで。

## 裏取り・注意点

- GitHub公式ドキュメントによると、Adaptiveは設定されたMaximum review effortを超えない範囲でLite、Balanced、Maxを選ぶ。組み込みの既定値はBalancedであり、Adaptiveではない。1レビューあたりのAIクレジット消費の概算平均はLite $0.25、Balanced $1.50、Max $10。実額はPRの規模等で変わり、GitHub Actions利用分は含まれない。依存関係脆弱性・ライセンス準拠スキャンは既定でオフで、レビュー消費に追加される。新しいpushごとの再レビューは設定時に実行される。これらは公式資料の説明であり、個別環境での請求額やレビュー品質を独立検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub Changelog（2026-12-15）: https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/ ; GitHub Docs「GitHub Copilot code review」: https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review ; GitHub Docs「Using GitHub Copilot code review」: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review

## 変更履歴

- 2027-01-01: 初回登録
