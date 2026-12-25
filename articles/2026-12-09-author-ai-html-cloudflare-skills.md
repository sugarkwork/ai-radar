---
name: "AIが作ったHTML、スマホで「コード」になって読めない問題。Cloudflare無料枠で非公開ページにして、自由に読める設定Skillsを配布します"
genre: "article"
url: "https://tetumemo.m-newsletter.com/posts/40a5ce8ff9470a27"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "詳細な初回設定とSkill一式は有料部分と明記されている。無料公開部分で確認できる手順と配布ファイルの内容は区別する。記事の運用件数は著者の報告。無料運用の可否は利用サービスと設定・利用量に依存する。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tetumemo/status/2133430839270854957"]
fetched_at: "2026-12-25T07:07:01.977230+00:00"
---

# AIが作ったHTML、スマホで「コード」になって読めない問題。Cloudflare無料枠で非公開ページにして、自由に読める設定Skillsを配布します

## テーマ

- AI生成のHTMLレポートをスマホから閲覧するため、Cloudflare Workers Static AssetsでHTMLを配信し、Cloudflare Accessで閲覧者を制限する構成を解説。繰り返し配備する手順をSkill「cloudflare-private-report-v1」にまとめたと紹介している。

## 著者の主張

- 著者は非公開レポート130件超の運用を報告。HTMLを作成し、slugを指定して配備を依頼し、未ログイン時のアクセスを確認してから返されたURLをスマホで開く流れを示す。配備成功、配置ファイルと元HTMLの一致、未ログイン時のAccessログイン画面への302転送を確認するという。302だけでは存在しないページも転送され得るため、配備の確認には不足すると説明している。

## 裏取り・注意点

- Cloudflare公式文書で静的HTMLの配信とAccessによる認証制限の仕組みを確認。静的アセットへのリクエストとWorkerスクリプトの実行には異なる料金条件がある。記事は初回セットアップの詳細と10ファイルのSkill一式を有料部分に収録すると記載している。302確認は著者の構成で示された確認方法であり、認証設定全体の安全性を単独で保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者記事 https://tetumemo.m-newsletter.com/posts/ai-generated-html-cloudflare-private-page-skills
Cloudflare Static Assets https://developers.cloudflare.com/workers/static-assets/
Cloudflare Access https://developers.cloudflare.com/workers/configuration/cloudflare-access/
料金と制限 https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/

## 変更履歴

- 2026-12-25: 初回登録
