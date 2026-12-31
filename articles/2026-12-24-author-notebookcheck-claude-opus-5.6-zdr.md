---
name: "Notebookcheck: Claude Opus 5.6のデータ保持とZDR適用条件"
genre: "article"
url: "https://www.notebookcheck.net/Anthropic-mandates-30-day-data-retention-on-Claude-Opus-5-6-even-for-ZDR-customers.1486906.0.html"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事はAnthropicの顧客向け通知や複数のプラットフォーム別資料を根拠に、Anthropic公式発表より詳細な適用条件、APIエラー、最大2年の保持などを述べている。公式発表で確認できたのはセルフサービス利用時の30日保持と企業向けZDRの提供までであり、個々のクラウドや例外の最新条件は契約・経路ごとの一次資料で確認が必要。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138488587251556369"]
fetched_at: "2026-12-31T05:26:02.716359+00:00"
---

# Notebookcheck: Claude Opus 5.6のデータ保持とZDR適用条件

## テーマ

- Claude Opus 5.6のデータ保持期間とZero Data Retention（ZDR）の適用条件について、Notebookcheckが報じた記事。

## 著者の主張

- Notebookcheckは、Opus 5.6では既定で30日間の保持が必要となり、既存のZDR利用者は対象モデル用の承認・例外がなければ既存ワークフローへそのまま追加できないと説明している。また、保持設定は一部の利用環境でワークスペース内の他モデルにも及ぶこと、違反フラグが付いたデータの保持期間が最長2年となる場合があることを報じている。これらの詳細は記事が参照する通知・プラットフォーム資料に基づく記述であり、独立した動作確認ではない。

## 裏取り・注意点

- Anthropicの2026-12-21公式発表では、セルフサービスのClaude Platform利用について、データはAnthropicまたはクラウド提供者により30日保持され、その後は限定例外を除き削除されると説明している。同発表は企業顧客向けZDRも案内している。したがって、記事の「ZDRが一律に無効」という読み方は避け、対象顧客・契約・提供プラットフォームごとの条件を確認する必要がある。記事に記された各クラウドのエラーコード、最長2年の保持、ワークスペース全体への適用は、ここで確認した公式発表本文だけでは個別に照合できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Notebookcheck記事（著者 Yuval Goel、2026-12-24公開、2026-12-26更新）。Anthropic公式発表「Introducing Claude Opus 5.6 and Claude Sonnet 5.6」（2026-12-21）。

## 変更履歴

- 2026-12-31: 初回登録
