---
name: "Audit Science: AI Platform Scans 498,000 Studies and Flags 1,833 Critical Errors"
genre: "article"
url: "https://takesonai.com/1729/audit-science-ai-scans-498000-studies-1833-findings"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "監査手順・件数・個別事例は記事の報告として記載。Audit Scienceの方法論・パイプラインページは今回本文を取得できず、個別の研究データや記事の照合結果も独立には再検証していない。記事内ではトップページとパイプラインの件数差も報告されているため、件数は取得時点・表示区分に依存する。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/studio_yebisu/status/2137722281409568920"]
fetched_at: "2027-01-01T18:04:49+00:00"
---

# Audit Science: AI Platform Scans 498,000 Studies and Flags 1,833 Critical Errors

## テーマ

- Audit Scienceによる科学論文のデータ・画像・計算上の不整合検出と、X上で拡散した紹介投稿のファクトチェック。

## 著者の主張

- 記事によれば、Audit Scienceは規則ベースのスキャナーとCodex・Claude系モデルを組み合わせて候補を検査する。記事は個別の監査例を紹介しつつ、拡散投稿にあったモデルの版名、サーバー費用、未報告率、Lancet Oncologyの事例について、サイト上で裏付けが見つからない、または数値が一致しないと述べる。

## 裏取り・注意点

- 記事はAudit Scienceの方法論ページとパイプラインを出典として挙げ、一般化できる科学全体のエラー率は算出できないという限界にも触れている。今回、方法論・パイプラインの一次ページは本文取得できず、記事に記載された集計や研究事例の照合結果は独立確認していない。記事はトップページとパイプラインで重大判定件数が異なるとも報告している。GitHubの対象リポジトリREADMEでは、決定的なRustスキャナー、公開検証ワークベンチ、重要度区分の説明を確認できた。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://takesonai.com/1729/audit-science-ai-scans-498000-studies-1833-findings
Audit Science 方法論: https://audit.science/methodology
Audit Science パイプライン: https://audit.science/pipeline
対象プロジェクトのGitHub README: https://github.com/marcusbuffett/science-audit

## 変更履歴

- 2027-01-01: 初回登録
