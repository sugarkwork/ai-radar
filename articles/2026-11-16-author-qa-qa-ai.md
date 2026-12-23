---
name: "QA生産性を爆上げさせるためのQA AIプラットフォーム構築"
genre: "article"
url: "https://zenn.dev/gatechnologies/articles/8bdea59269eb10"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "unverified。著者の導入報告に基づく。実用性・再現性および生産性向上の独立検証は未実施。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:47:10.955591+00:00"
---

# QA生産性を爆上げさせるためのQA AIプラットフォーム構築

## テーマ

- GA technologiesのQA AIプラットフォームGAQの構築事例。テスト計画・設計・レビュー・実行・起票・修正確認・品質報告をSkillに分割し、成果物をMarkdownでGitHubに集約する。各工程の節目で人が判断する構成。

## 著者の主張

- 著者はtest-plan、test-design、test-review、test-run、test-run-mobile、bug-ticket、fix-verify、quality-report、test-summary、e2e-implement、enhance-qa、env-setupを実装したと説明する。E2E実装にはPlaywrightやAppiumを使用。定着には架空プロジェクトでのライブデモ、GitHubのハンズオン、個別の伴走、Slackでの要望受付と迅速な改善を実施したという。

## 裏取り・注意点

- 著者はテストケースの半分以上をAIが実行する段階に達したと報告。生産性をメンバー1人あたりのQA活動数で測ることは今後の予定としている。記事は工程と運用の参考資料であり、実機での再現性や他チームでの効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GA technologies所属のakkiによる構築担当者の技術記事。https://zenn.dev/gatechnologies/articles/8bdea59269eb10

## 変更履歴

- 2026-12-23: 初回登録
